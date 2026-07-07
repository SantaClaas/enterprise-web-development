# Implementation Highlights

## 1. Timer-Datenmodell: Liste von Start/Pause-Einträgen

Der Timer speichert keine einfache Startzeit, sondern eine **Liste von `TimerStartPause`-Einträgen** – ein Paar aus `startedAt` und `pausedAt` pro Periode.

```java
// Timer.java
@OneToMany(mappedBy = "timer", cascade = CascadeType.ALL, orphanRemoval = true)
@OrderBy("startedAt ASC")
private List<TimerStartPause> startPauseEntries = new ArrayList<>();

public boolean isRunning() {
    TimerStartPause last = getLastEntry();
    return last != null && last.getPausedAt() == null;
}
```

Beim Stoppen werden alle Einträge zu separaten Zeiteinträgen konvertiert. Die Antwort an den Client enthält `accumulatedMilliseconds` (Summe aller abgeschlossenen Perioden) und `currentPeriodStart` – der Client addiert die laufende Periode selbst, damit die Anzeige sekundengenau tickt ohne ständige Server-Anfragen.

**Warum:** Neustart der App oder Browser-Refresh verliert keinen Fortschritt. Pause/Resume funktioniert korrekt über mehrere Perioden hinweg.

---

## 2. Temporal API mit bedingtem Polyfill-Import

Die gesamte Datums- und Zeitlogik nutzt die **Temporal API** statt `Date`.

```ts
// index.tsx – Polyfill nur bei Bedarf nachladen
if (!("Temporal" in globalThis)) {
  const { Temporal, toTemporalInstant } = await import("temporal-polyfill");
  globalThis.Temporal = Temporal;
}
```

Vite generiert dadurch zwei separate JS-Bundles: eines nur mit dem Polyfill, eines ohne. Browser mit nativer Temporal-Unterstützung laden den Polyfill gar nicht.

```ts
// times/new.tsx – korrekte Zeitzonenkonvertierung
const start = date.toZonedDateTime({ plainTime: startTime, timeZone });
// Zeitzonenname entfernen, damit Java es parsen kann
body: JSON.stringify({ start: start.toString({ timeZoneName: "never" }) })
```

`Temporal.PlainDate` + `Temporal.PlainTime` → `ZonedDateTime` → `Instant`. Keine Zeitzonenbugs durch implizite Konvertierungen.

---

## 3. Branded Types für IDs

```ts
// user.ts
export type UserId = string & { __brand: "UserId" };

// time.ts
export type TimeId = string & { __brand: "TimeId" };
```

`UserId` und `TimeId` sind zur Laufzeit beide `string`, der TypeScript-Compiler verbietet aber das Verwechseln der beiden. Eine Funktion, die `UserId` erwartet, akzeptiert kein `TimeId` – und umgekehrt.

---

## 4. JWT als `httpOnly`-Cookie statt Bearer-Token

```java
// AuthController.java
ResponseCookie cookie = ResponseCookie.from(JwtService.COOKIE_NAME, token)
    .httpOnly(true)   // JS kann das Cookie nicht lesen → kein XSS-Risiko
    .secure(true)
    .sameSite("Strict")
    .maxAge(Duration.ofMinutes(60))
    .build();

// User-ID wird im Body zurückgegeben, weil das httpOnly-Cookie
// für JS nicht sichtbar ist.
return ResponseEntity.ok()
    .header(HttpHeaders.SET_COOKIE, cookie.toString())
    .body(userDetails.getId().toString());
```

Üblicher Fehler: JWT im `localStorage` → anfällig für XSS. Hier: `httpOnly`-Cookie + `SameSite=Strict` → kein JS-Zugriff, kein CSRF-Risiko.

---

## 5. Floating Action Button per Context-Pattern

Der FAB wird im Layout gerendert, wird aber von Child-Routes konfiguriert – ohne Prop-Drilling.

```ts
// FloatingActionButton.tsx
export function FloatingActionButton(props) {
  const [, setFab] = useContext(context);

  createEffect(() => {
    setFab({ to: props.to, label: props.label, icon: props.icon });
  });

  onCleanup(() => setFab(undefined)); // wird beim Verlassen der Route bereinigt

  return undefined; // rendert nichts selbst
}
```

In der Route wird `<FloatingActionButton to="/times/new" ... />` gerendert und registriert sich im Context. `onCleanup` sorgt dafür, dass er beim Routenwechsel verschwindet.

---

## 6. `data-testid` automatisch aus dem Production-Build entfernen

```ts
// vite.config.ts
function removeDataTestId() {
  return {
    name: "remove-data-testid",
    apply: "build",          // nur im Build, nicht im Dev-Server
    enforce: "pre",
    transform(code, id) {
      if (!/\.[jt]sx?$/.test(id)) return;
      return code
        .replace(/\s+data-testid="[^"]*"/g, "")
        .replace(/\s+data-testid=\{[^}]*\}/g, "");
    },
  };
}
```

Kein separates Babel-Plugin, keine Konfigurationsdatei – einfaches Custom-Vite-Plugin mit Regex-Transform. Test-IDs sind im Quellcode für Lesbarkeit da, landen aber nicht im Production-Bundle.

---

## 7. Infinite Scroll mit `IntersectionObserver`

```ts
// times.tsx
let sentinel!: HTMLDivElement;
onMount(() => {
  const observer = new IntersectionObserver(
    ([entry]) => {
      if (entry.isIntersecting && timesQuery.hasNextPage && !timesQuery.isFetchingNextPage) {
        void timesQuery.fetchNextPage();
      }
    },
    { rootMargin: "200px" },  // 200px vor dem Ende vorladen
  );
  observer.observe(sentinel);
  onCleanup(() => observer.disconnect());
});
```

Kein externes Library. Ein unsichtbares `<div ref={sentinel}>` am Ende der Liste – sobald es in den Viewport kommt (mit 200px Vorlauf), wird die nächste Seite geladen.

---

## 8. Typsicheres Discriminated Union für den Timer

```ts
// timer.ts
export type TimerData = {
  accumulatedMilliseconds: number;
  entries: TimerEntry[];
} & (
  | { status: "RUNNING"; currentPeriodStart: string }
  | { status: "PAUSED"; currentPeriodStart?: never }
);
```

Wenn `status === "RUNNING"`, ist `currentPeriodStart` ein `string` (required). Wenn `status === "PAUSED"`, existiert `currentPeriodStart` nicht (`never`). TypeScript erzwingt das im Client-Code.

---

## 9. Mozilla Fluent für i18n mit Browser-Sprachverhandlung

```ts
// i18n.tsx
function getInitialLocale(): SupportedLocale {
  const saved = localStorage.getItem(LOCALE_STORAGE_KEY);
  if (saved && SUPPORTED_LOCALES.includes(saved)) return saved;

  const negotiated = negotiateLanguages(
    Array.from(navigator.languages),
    SUPPORTED_LOCALES,
    { defaultLocale: "en-US" },
  )[0];
  return negotiated ?? "en-US";
}

createEffect(() => {
  document.documentElement.lang = locale(); // lang-Attribut reaktiv aktualisieren
});
```

`@fluent/langneg` verhandelt zwischen den Browser-Präferenzen (`navigator.languages`) und den unterstützten Locales. Die gespeicherte Einstellung hat Vorrang, Fallback ist die Browser-Sprache, dann Englisch.

---

## 10. Playwright E2E-Setup: idempotenter Test-User mit Datenseeding

```ts
// auth.setup.ts
setup("authenticate", async ({ page, request }) => {
  // 409 = User existiert bereits → kein Problem
  await request.post("/api/sign-ups", { data: { username, password } });

  // Login über die echte UI
  await page.goto("/sign-in");
  await page.getByTestId("sign-in-submit").click();

  // page.request teilt die Auth-Cookies der UI-Anmeldung
  const userId = await (await page.request.get("/api/users/current/id")).text();

  // Mindestens 1 Organisation, 1 Projekt, 1 Zeiteintrag sicherstellen
  // damit alle Tests von einem definierten Zustand ausgehen
  ...

  await page.context().storageState({ path: authFile }); // Auth für alle Tests speichern
});
```

Der Setup-Schritt läuft einmal vor allen Tests. Alle anderen Spec-Dateien erben den gespeicherten Auth-Zustand – kein Login in jedem Test.

---

## 11. Invokers API für den "Projekt auswählen"-Dialog

```tsx
// timer.tsx
<button
  commandfor="select-project-dialog"
  command="show-modal"        // HTML-Attribut, kein onClick
  class="button"
>
  {t("timer-stop")}
</button>

<dialog id="select-project-dialog" closedby="any" ref={selectProjectDialog}>
  ...
</dialog>
```

Die Invokers API (`commandfor`/`command`) öffnet das `<dialog>`-Element deklarativ ohne JavaScript-Handler. Polyfill via `invokers-polyfill`. `closedby="any"` schließt den Dialog bei Klick außerhalb – ebenfalls deklarativ.

---

## 12. Auto Code-Splitting per Route

```ts
// vite.config.ts
tanstackRouter({
  target: "solid",
  autoCodeSplitting: true,  // jede Route wird ein eigener Chunk
})
```

Jede Route-Datei wird automatisch zu einem separaten JS-Chunk. Die Organisations-Verwaltung wird z. B. erst geladen, wenn der Nutzer dorthin navigiert.

---

## 13. Optimistische Updates – sofort navigieren, im Hintergrund mutieren

In `organizations/new.tsx` und `projects/$id.edit.tsx` wird `navigate()` **sofort** nach dem Submit aufgerufen – bevor der Server geantwortet hat. Die Mutation läuft im Hintergrund.

```ts
// organizations/new.tsx
async function handleSubmit(event) {
  const name = ...;
  createMutation.mutate(name);   // feuert – wartet NICHT
  await navigate({ to: "/organizations" });  // sofort weg
}

// useMutation onMutate – Cache sofort aktualisieren
onMutate: async (name, context) => {
  await context.client.cancelQueries(queryOptions);          // laufende Refetches abbrechen
  const previous = context.client.getQueryData(queryOptions.queryKey);  // Snapshot
  context.client.setQueryData(queryOptions.queryKey, (old) =>
    [...old, { name }]   // optimistisch: neue Org ohne id eintragen
  );
  return { userId, previous };  // Rollback-Daten
},

// Fehlerfall: Rollback + zurück zum Formular mit vorausgefülltem Wert
onError: async (_err, name, result, context) => {
  context.client.setQueryData(query(result?.userId).queryKey, result?.previous);
  await navigate({ to: Route.fullPath, search: { name } });  // Eingabe bleibt erhalten
},
```

Die `OptimisticOrganization`-Type (ohne `id`) ist ein `Omit<Organization, "id">` – der `isOrganization`-Guard (`"id" in org`) verhindert, dass die UI-Elemente wie "Bearbeiten" oder "Löschen" auf eine noch nicht gespeicherte Org reagieren.

---

## 14. Fehlerwiederherstellung über URL Search Params

Wenn eine Mutation fehlschlägt, navigiert `onError` zurück zum Formular **mit dem fehlgeschlagenen Eingabewert im URL**:

```ts
// organizations/new.tsx
await navigate({ to: Route.fullPath, search: { name } });
```

```ts
// validateSearch in der Route stellt Typsicherheit für den URL-Parameter sicher
validateSearch(search) {
  if (search.name && typeof search.name === "string") return { name: search.name };
  return {};
}
```

```tsx
// Das Formularfeld liest den Wert aus den Search Params
<input value={search().name ?? ""} />
```

Der Nutzer sieht die Fehlermeldung und sein Eingabewert steht noch im Feld – ohne dass irgendetwas im State gespeichert werden muss. Der URL *ist* der State.

---

## 15. `idQuery` als globales Auth-Signal

```ts
// user.ts
export const idQuery = queryOptions({
  queryKey: [QUERY_BASE, "id"],
  async queryFn() {
    const response = await fetch("/api/users/current/id");
    if (response.status === 401 || response.status === 403)
      throw new UnauthenticatedError("User is not authenticated");
    return (await response.text()) as UserId;
  },
  staleTime: Infinity,  // wird nie automatisch neu geladen
  gcTime: Infinity,     // bleibt für immer im Cache
  retry: false,
});
```

Der `/api/users/current/id`-Endpunkt ist der einzige Weg für JS, den Auth-Status zu prüfen – das Cookie selbst ist `httpOnly` und nicht lesbar. `staleTime: Infinity` verhindert unnötige Re-Fetches. Beim Abmelden wird der Query manuell invalidiert, was alle abhängigen Queries kaskadierend entwerted.

```ts
// index.tsx – optimistisch vorladen, bevor die erste Route rendert
void queryClient.prefetchQuery(idQuery);
```

---

## 16. Lazy-erstellte Standard-Organisation und -Projekt

```java
// UsersController.java – beim ersten Abruf der Projekte
user.getOrganizations().forEach(organization -> {
    if (organization.getProjects().isEmpty()) {
        Project defaultProject = new Project();
        defaultProject.setName(organization.getName() + " Project");
        organization.addProject(defaultProject);
        organizationRepository.save(organization);
    }
});
```

Neue Nutzer landen direkt auf der Zeiterfassung und können sofort loslegen – kein Setup-Flow nötig. Organisation und Standardprojekt werden beim ersten `GET /projects`-Aufruf erstellt, wenn sie noch nicht existieren. Das ist ein **Get-or-Create on Read**-Muster.

---

## 17. Batch-Bearbeitung von Zeiten mit einem `<form>` + mehreren `<fieldset>`

```tsx
// times.tsx – eine Form, mehrere Fieldsets
<form id={editFormId} onSubmit={handleEditSubmit}>
  <For each={properties.times}>
    {(time) => (
      <fieldset id={`time-${time.id}`}>
        <input type="hidden" name="time-id" value={time.id} />
        <input type="time" name={`start-${time.id}`} />
        <input type="time" name={`end-${time.id}`} />
        <input type="checkbox" name={`delete-${time.id}`} />  {/* markiert zum Löschen */}
      </fieldset>
    )}
  </For>
</form>
```

Ein einzelner Submit sammelt alle Änderungen des Tages. `handleEditSubmit` iteriert `form.elements`, liest pro `<fieldset>` aus ob die Zeit zu löschen oder zu aktualisieren ist, und schickt Updates und Löschungen **parallel** an die API:

```ts
const updatePromise = times.length > 0 ? updateTimes(...) : Promise.resolve();
const deletePromise = idsToDelete.length > 0 ? deleteTimes(...) : Promise.resolve();
await Promise.all([updatePromise, deletePromise]);
```

---

## 18. Mindest-Touch-Target per CSS Pseudo-Element

```tsx
// TopAppBar.tsx
<button
  class="relative p-3
    before:absolute before:top-1/2 before:left-1/2
    before:size-[max(100%,44px)] before:-translate-1/2
    pointer-fine:before:hidden"
>
```

Das `::before`-Pseudo-Element erweitert den klickbaren Bereich auf mindestens 44×44 px (WCAG 2.5.5) – nur auf Touchscreens (`pointer: coarse`). Auf Maus-Geräten (`pointer: fine`) wird es mit `pointer-fine:before:hidden` ausgeblendet. Kein JS, kein `padding`-Hack.

---

## 19. Navigations-Aktiv-Zustand rein per CSS

```tsx
// Navigation.tsx
<Link to="/times" class="group block">
  <div class="group-[.active]:bg-secondary-container fill-on-surface-variant group-[.active]:fill-on-secondary-container">
    <Icon name="calendar-month"        class="block group-[.active]:hidden" />  {/* outline */}
    <Icon name="calendar-month-filled" class="hidden group-[.active]:block" />  {/* filled */}
  </div>
</Link>
```

TanStack Router setzt `.active` auf aktive Links. Tailwinds `group-[.active]:` Selector wechselt Hintergrundfarbe und tauscht das Outline-Icon gegen das Filled-Icon aus. Kein JS-State, kein `isActive`-Prop.

---

## 20. Route-Loader mit AbortController

```ts
// organizations/$id/members/index.tsx
async loader({ params, abortController }) {
  const response = await fetch(`/api/organizations/${params.id}`, {
    signal: abortController.signal,   // wird abgebrochen wenn Navigation abbricht
  });
  ...
}
```

Wenn der Nutzer während des Ladens zurücknavigiert, bricht TanStack Router den Loader ab. Das `signal` leitet den Abbruch an `fetch` weiter – kein hängendes Request.

---

## 21. `defaultPreload: "intent"` + View Transitions

```ts
// index.tsx
const router = createRouter({
  defaultPreload: "intent",         // Route auf hover/focus vorladen
  defaultViewTransition: true,      // CSS View Transitions für alle Navigationswechsel
  scrollRestoration: true,          // Scrollposition bei Zurück-Navigation wiederherstellen
});
```

- **intent preload**: Route-Loader und -Daten werden geladen, sobald der Nutzer den Mauszeiger über einen Link bewegt oder er fokussiert wird. Navigation fühlt sich dadurch sofort an.
- **View Transitions**: Nativer Browser-API für animierte Seitenwechsel ohne eine Animation-Library.
- **scrollRestoration**: Wichtig für die endlos scrollenden Listen – die Position bleibt beim Zurücknavigieren erhalten.
