# Airport-Passenger-Information-System
/* Airport Passenger Information System - Final version (Month 3)
   Course: C Programming (DCSE0151)  Author: Ravindra Shukla, 0261CSDS115
   Build : gcc -Wall -Wextra -o airport airport.c   (add -DDEBUG for logging) */
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <ctype.h>
 
#define DATA_FILE "passengers.dat"   /* binary store, one record per passenger */
#define CSV_FILE  "passengers.csv"   /* text export for spreadsheets           */
#define MAX_AGE   120
#ifdef DEBUG
#define LOG(msg) fprintf(stderr, "[debug] %s\n", msg)
#else
#define LOG(msg) ((void)0)
#endif
 
typedef enum { BOOKED, CHECKED_IN, BOARDED } Status;
static const char *STATUS_NAME[] = { "Booked", "Checked-in", "Boarded" };
 
typedef struct {
    int id; char name[50]; int age; char passport[20];
    char flight[10]; char destination[30]; char seat[5]; int status;
} Passenger;
 
static Passenger *list = NULL;   /* file-level: shared by all functions */
static int count = 0, cap = 0;
 
/* ---------- input helpers ---------- */
static void get_str(const char *prompt, char *buf, size_t n) {
    char tmp[128];
    printf("%s", prompt);
    if (!fgets(tmp, sizeof tmp, stdin)) tmp[0] = '\0';
    tmp[strcspn(tmp, "\r\n")] = '\0';
    snprintf(buf, n, "%s", tmp);
}
static int get_int(const char *prompt, int lo, int hi, int *out) {
    char b[64], *e;
    get_str(prompt, b, sizeof b);
    long v = strtol(b, &e, 10);
    if (e == b || *e != '\0' || v < lo || v > hi) { puts("Invalid number."); return 0; }
    *out = (int)v; return 1;
}
static void copy_to(char *d, size_t n, const char *s) {   /* bounded copy */
    size_t l = strlen(s); if (l >= n) l = n - 1;
    memcpy(d, s, l); d[l] = '\0';
}
static void upper(char *s) { for (; *s; s++) *s = (char)toupper((unsigned char)*s); }
static int contains(const char *h, const char *n) {
    size_t hl = strlen(h), nl = strlen(n);
    for (size_t i = 0; i + nl <= hl; i++) {
        size_t j = 0;
        while (j < nl && tolower((unsigned char)h[i+j]) == tolower((unsigned char)n[j])) j++;
        if (j == nl) return 1;
    }
    return 0;
}
static int valid_seat(const char *s) {            /* 1-3 digits + one letter */
    int i = 0;
    while (isdigit((unsigned char)s[i])) i++;
    return i >= 1 && i <= 3 && isalpha((unsigned char)s[i]) && s[i+1] == '\0';
}
 
/* ---------- file handling ---------- */
static void save_all(void) {
    FILE *f = fopen(DATA_FILE, "wb");
    if (!f) { perror("save"); return; }
    fwrite(list, sizeof(Passenger), (size_t)count, f);
    fclose(f); LOG("data saved");
}
static void load_all(void) {
    FILE *f = fopen(DATA_FILE, "rb");
    if (!f) return;
    fseek(f, 0, SEEK_END); long sz = ftell(f); rewind(f);
    int n = (int)(sz / (long)sizeof(Passenger));
    if (n > 0 && (list = malloc((size_t)n * sizeof(Passenger))) != NULL) {
        cap = n; count = (int)fread(list, sizeof(Passenger), (size_t)n, f);
    }
    fclose(f); LOG("data loaded");
}
static void export_csv(void) {
    FILE *f = fopen(CSV_FILE, "w");
    if (!f) { perror("export"); return; }
    fprintf(f, "ID,Name,Age,Passport,Flight,Destination,Seat,Status\n");
    for (int i = 0; i < count; i++) {
        const Passenger *p = &list[i];
        fprintf(f, "%d,\"%s\",%d,%s,%s,\"%s\",%s,%s\n", p->id, p->name, p->age,
                p->passport, p->flight, p->destination, p->seat, STATUS_NAME[p->status]);
    }
    long sz = ftell(f); fclose(f);
    printf("Exported %d records to %s (%ld bytes).\n", count, CSV_FILE, sz);
}
 
/* ---------- record helpers ---------- */
static int next_id(void) {                         /* static keeps the counter */
    static int next = 0;
    if (next == 0) { next = 1000; for (int i = 0; i < count; i++) if (list[i].id > next) next = list[i].id; }
    return ++next;
}
static int find_id(int id) { for (int i = 0; i < count; i++) if (list[i].id == id) return i; return -1; }
static int find_passport(const char *pp) { for (int i = 0; i < count; i++) if (!strcmp(list[i].passport, pp)) return i; return -1; }
static int seat_taken(const char *fl, const char *seat, int skip) {
    for (int i = 0; i < count; i++)
        if (list[i].id != skip && !strcmp(list[i].flight, fl) && !strcmp(list[i].seat, seat)) return 1;
    return 0;
}
static void print_row(const Passenger *p) {
    printf("%-5d %-18s %-3d %-10s %-7s %-12s %-5s %s\n", p->id, p->name, p->age,
           p->passport, p->flight, p->destination, p->seat, STATUS_NAME[p->status]);
}
static void print_header(void) { printf("%-5s %-18s %-3s %-10s %-7s %-12s %-5s %s\n", "ID","Name","Age","Passport","Flight","Destination","Seat","Status"); }
 
/* ---------- Module 1 ---------- */
static void add_passenger(void) {
    Passenger p; int age; memset(&p, 0, sizeof p);
    get_str("Name: ", p.name, sizeof p.name);
    if (!p.name[0]) { puts("Name is required."); return; }
    if (!get_int("Age (0-120): ", 0, MAX_AGE, &age)) return;
    p.age = age;
    get_str("Passport: ", p.passport, sizeof p.passport); upper(p.passport);
    if (!p.passport[0]) { puts("Passport is required."); return; }
    if (find_passport(p.passport) >= 0) { puts("Duplicate passport rejected."); return; }
    get_str("Flight: ", p.flight, sizeof p.flight); upper(p.flight);
    get_str("Destination: ", p.destination, sizeof p.destination);
    if (!p.flight[0]) { puts("Flight is required."); return; }
    if (count == cap) {
        int nc = cap ? cap * 2 : 4;
        Passenger *t = realloc(list, (size_t)nc * sizeof(Passenger));
        if (!t) { puts("Out of memory."); return; }
        list = t; cap = nc;
    }
    p.id = next_id(); p.status = BOOKED;
    list[count++] = p; save_all();
    printf("Added passenger ID %d.\n", p.id);
}
static void show_all(void) {
    print_header();
    for (int i = 0; i < count; i++) print_row(&list[i]);
    printf("Total: %d\n", count);
}
static void search(void) {
    char q[50]; int hits = 0;
    get_str("ID, name part or flight: ", q, sizeof q);
    if (!q[0]) return;
    char *e; long id = strtol(q, &e, 10);
    print_header();
    for (int i = 0; i < count; i++)
        if ((*e == '\0' && list[i].id == id) || (*e != '\0' && (contains(list[i].name, q) || contains(list[i].flight, q))))
            { print_row(&list[i]); hits++; }
    printf("%d match(es).\n", hits);
}
static void edit_passenger(void) {
    int id, i; char t[50];
    if (!get_int("ID to edit: ", 1, 999999, &id)) return;
    if ((i = find_id(id)) < 0) { puts("Not found."); return; }
    Passenger *p = &list[i];
    get_str("New name (blank = keep): ", t, sizeof t);  if (t[0]) copy_to(p->name, sizeof p->name, t);
    get_str("New age (blank = keep): ", t, sizeof t);
    if (t[0]) { char *e; long v = strtol(t, &e, 10); if (*e == '\0' && v >= 0 && v <= MAX_AGE) p->age = (int)v; else puts("Age ignored."); }
    get_str("New flight (blank = keep): ", t, sizeof t); upper(t);
    if (t[0] && strcmp(t, p->flight)) { copy_to(p->flight, sizeof p->flight, t); p->seat[0] = '\0'; p->status = BOOKED; puts("Flight changed: seat and status reset."); }
    get_str("New destination (blank = keep): ", t, sizeof t); if (t[0]) copy_to(p->destination, sizeof p->destination, t);
    save_all(); puts("Updated.");
}
static void delete_passenger(void) {
    int id, i; char c[8];
    if (!get_int("ID to delete: ", 1, 999999, &id)) return;
    if ((i = find_id(id)) < 0) { puts("Not found."); return; }
    get_str("Confirm delete (y/n): ", c, sizeof c);
    if (tolower((unsigned char)c[0]) != 'y') { puts("Cancelled."); return; }
    memmove(&list[i], &list[i+1], (size_t)(count - i - 1) * sizeof(Passenger));
    count--; save_all(); puts("Deleted.");
}
 
/* ---------- Module 2 + 3: state changes through pointers ---------- */
static int do_checkin(Passenger *p, const char *seat) {
    if (p->status != BOOKED) { puts("Passenger is not in Booked state."); return 0; }
    if (!valid_seat(seat)) { puts("Bad seat format (example 12A)."); return 0; }
    if (seat_taken(p->flight, seat, p->id)) { puts("Seat already taken on this flight."); return 0; }
    snprintf(p->seat, sizeof p->seat, "%s", seat); p->status = CHECKED_IN; return 1;
}
static int do_board(Passenger *p) {
    if (p->status == BOARDED) { puts("Already boarded."); return 0; }
    if (p->status != CHECKED_IN) { puts("Boarding refused: check-in not done."); return 0; }
    p->status = BOARDED; return 1;
}
static void check_in(void) {
    int id, i; char seat[16];
    if (!get_int("ID to check in: ", 1, 999999, &id)) return;
    if ((i = find_id(id)) < 0) { puts("Not found."); return; }
    get_str("Seat: ", seat, sizeof seat); upper(seat);
    if (do_checkin(&list[i], seat)) { save_all(); printf("Checked in, seat %s.\n", list[i].seat); }
}
static void board(void) {
    int id, i;
    if (!get_int("ID to board: ", 1, 999999, &id)) return;
    if ((i = find_id(id)) < 0) { puts("Not found."); return; }
    if (do_board(&list[i])) { save_all(); puts("Boarded."); }
}
static int cmp_seat(const void *a, const void *b) {
    const Passenger *x = *(const Passenger *const *)a, *y = *(const Passenger *const *)b;
    int nx = atoi(x->seat), ny = atoi(y->seat);
    return nx != ny ? nx - ny : strcmp(x->seat, y->seat);
}
static void manifest(void) {
    char fl[10]; const Passenger **v = malloc((size_t)(count ? count : 1) * sizeof *v); int n = 0;
    get_str("Flight: ", fl, sizeof fl); upper(fl);
    if (!v) return;
    for (int i = 0; i < count; i++) if (!strcmp(list[i].flight, fl)) v[n++] = &list[i];
    qsort(v, (size_t)n, sizeof *v, cmp_seat);        /* stored order untouched */
    print_header();
    for (int i = 0; i < n; i++) print_row(v[i]);
    printf("%d passenger(s) on %s.\n", n, fl); free(v);
}
static void stats(void) {
    int c[3] = {0, 0, 0};
    for (int i = 0; i < count; i++) c[list[i].status]++;
    printf("Booked %d, Checked-in %d, Boarded %d, Total %d\n", c[0], c[1], c[2], count);
    for (int i = 0; i < count; i++) {
        int seen = 0, tot = 0, bd = 0;
        for (int j = 0; j < i; j++) if (!strcmp(list[j].flight, list[i].flight)) seen = 1;
        if (seen) continue;
        for (int j = 0; j < count; j++) if (!strcmp(list[j].flight, list[i].flight)) { tot++; bd += list[j].status == BOARDED; }
        printf("Flight %s: %d/%d boarded\n", list[i].flight, bd, tot);
    }
}
 
int main(void) {
    int ch;
    load_all();
    for (;;) {
        puts("\n1 Add  2 List  3 Search  4 Edit  5 Delete  6 Check-in  7 Board\n8 Manifest  9 Stats  10 Export CSV  0 Exit");
        if (!get_int("Choice: ", 0, 10, &ch)) continue;
        switch (ch) {
            case 1: add_passenger(); break;   case 2: show_all(); break;
            case 3: search(); break;          case 4: edit_passenger(); break;
            case 5: delete_passenger(); break; case 6: check_in(); break;
            case 7: board(); break;           case 8: manifest(); break;
            case 9: stats(); break;           case 10: export_csv(); break;
            case 0: free(list); return 0;
        }
    }
}
