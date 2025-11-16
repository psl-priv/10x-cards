
# Product Requirements Document (PRD)
# Aplikacja do Nauki Fiszek - MVP

**Wersja:** 1.0
**Data:** 2025-11-02
**Autor:** Product Team
**Status:** Draft
**Termin realizacji:** 1 miesiąc (do 2025-12-02)

---

## 1. Executive Summary

### 1.1 Cel Produktu
Stworzenie prostej aplikacji MVP do nauki języka angielskiego za pomocą fiszek, które są automatycznie generowane z tekstu dostarczonego przez użytkownika.

### 1.2 Problem
Użytkownicy potrzebują szybkiego sposobu na tworzenie fiszek do nauki z własnych materiałów (artykuły, notatki, teksty) bez manualnego przepisywania i tłumaczenia.

### 1.3 Rozwiązanie
Aplikacja webowa, która:
- Automatycznie generuje fiszki dwustronne (PL ↔ EN) z wklejonego tekstu
- Umożliwia zarządzanie wygenerowanymi fiszkami
- Oferuje prosty system nauki z timerem 1-minutowym

### 1.4 Zakres MVP
**W zakresie:**
- Autentykacja użytkowników (login/hasło)
- Automatyczne generowanie fiszek z tekstu
- Zarządzanie fiszkami (przeglądanie, usuwanie, archiwizacja)
- Prosty system nauki z limitem czasowym
- Zarządzanie kontem (zmiana hasła, usuwanie konta)

**Poza zakresem MVP:**
- Algorytmy Spaced Repetition
- Statystyki i raporty
- Gamifikacja
- Więcej niż 2 języki
- Integracje zewnętrzne
- Aplikacja mobilna

---

## 2. Wymagania Funkcjonalne

### 2.1 Autentykacja i Autoryzacja

#### FR-AUTH-001: Rejestracja Użytkownika
**Priorytet:** MUST HAVE  
**Opis:** Użytkownik może utworzyć nowe konto podając email i hasło.

**Kryteria Akceptacji:**
- Formularz rejestracji z polami: email, hasło, potwierdzenie hasła
- Walidacja formatu email
- Walidacja siły hasła (min. 8 znaków, wielkie/małe litery, cyfry)
- Komunikat o sukcesie/błędzie
- Automatyczne hashowanie hasła (Bcrypt/Argon2)
- Unikalność email w systemie

#### FR-AUTH-002: Logowanie
**Priorytet:** MUST HAVE  
**Opis:** Zarejestrowany użytkownik może zalogować się do systemu.

**Kryteria Akceptacji:**
- Formularz logowania z polami: email, hasło
- Generowanie JWT token po poprawnym logowaniu
- Token ważny przez 15 minut
- Refresh token dla przedłużenia sesji
- Komunikat o błędnych danych logowania
- Rate limiting (max 5 prób/minutę)

#### FR-AUTH-003: Zmiana Hasła
**Priorytet:** MUST HAVE  
**Opis:** Zalogowany użytkownik może zmienić swoje hasło.

**Kryteria Akceptacji:**
- Formularz z polami: stare hasło, nowe hasło, potwierdzenie nowego hasła
- Weryfikacja starego hasła
- Walidacja nowego hasła (jak przy rejestracji)
- Komunikat o sukcesie/błędzie
- Wylogowanie po zmianie hasła

#### FR-AUTH-004: Usuwanie Konta
**Priorytet:** MUST HAVE  
**Opis:** Użytkownik może trwale usunąć swoje konto wraz z wszystkimi danymi.

**Kryteria Akceptacji:**
- Potwierdzenie akcji (modal z ostrzeżeniem)
- Weryfikacja hasła przed usunięciem
- Usunięcie wszystkich danych użytkownika (fiszki, postęp)
- Wylogowanie i przekierowanie na stronę główną
- Brak możliwości odzyskania konta

### 2.2 Generowanie Fiszek

#### FR-FLASH-001: Wklejanie Tekstu
**Priorytet:** MUST HAVE  
**Opis:** Użytkownik może wkleić tekst, z którego zostaną wygenerowane fiszki.

**Kryteria Akceptacji:**
- Pole tekstowe z limitem 500 znaków
- Licznik znaków w czasie rzeczywistym
- Komunikat o przekroczeniu limitu
- Przycisk "Generuj fiszki"
- Walidacja: tekst nie może być pusty

#### FR-FLASH-002: Automatyczne Generowanie Fiszek
**Priorytet:** MUST HAVE  
**Opis:** System automatycznie generuje fiszki dwustronne z dostarczonego tekstu.

**Kryteria Akceptacji:**
- Podział tekstu na sensowne fragmenty (słowa, frazy, zdania)
- Automatyczne tłumaczenie PL → EN lub EN → PL
- Wykrywanie języka źródłowego
- Generowanie fiszek ze statusem "pending"
- Maksymalnie 20 fiszek z jednego tekstu
- Obsługa błędów API tłumaczeń
- Loader podczas generowania

#### FR-FLASH-003: Akceptacja/Odrzucanie Fiszek
**Priorytet:** MUST HAVE  
**Opis:** Użytkownik może przejrzeć wygenerowane fiszki i zdecydować, które chce zachować.

**Kryteria Akceptacji:**
- Lista wygenerowanych fiszek z podglądem obu stron
- Przycisk "Akceptuj" dla każdej fiszki
- Przycisk "Odrzuć" dla każdej fiszki
- Możliwość akceptacji/odrzucenia wszystkich naraz
- Zaakceptowane fiszki otrzymują status "active"
- Odrzucone fiszki są usuwane

### 2.3 Zarządzanie Fiszkami

#### FR-FLASH-004: Lista Fiszek
**Priorytet:** MUST HAVE  
**Opis:** Użytkownik może przeglądać wszystkie swoje aktywne fiszki.

**Kryteria Akceptacji:**
- Lista wszystkich fiszek ze statusem "active"
- Wyświetlanie obu stron fiszki (PL i EN)
- Sortowanie: najnowsze na górze
- Paginacja (20 fiszek na stronę)
- Licznik wszystkich fiszek
- Pusty stan gdy brak fiszek

#### FR-FLASH-005: Usuwanie Fiszki
**Priorytet:** MUST HAVE  
**Opis:** Użytkownik może usunąć fiszkę, której już nie potrzebuje.

**Kryteria Akceptacji:**
- Przycisk "Usuń" przy każdej fiszce
- Potwierdzenie akcji (modal)
- Trwałe usunięcie z bazy danych
- Komunikat o sukcesie
- Odświeżenie listy

#### FR-FLASH-006: Archiwizacja Fiszki
**Priorytet:** SHOULD HAVE  
**Opis:** Użytkownik może odłożyć na bok fiszki, które już opanował.

**Kryteria Akceptacji:**
- Przycisk "Archiwizuj" przy każdej fiszce
- Zmiana statusu na "archived"
- Zarchiwizowane fiszki nie pojawiają się w nauce
- Możliwość przywrócenia z archiwum
- Osobna zakładka "Archiwum"

### 2.4 System Nauki

#### FR-LEARN-001: Rozpoczęcie Sesji Nauki
**Priorytet:** MUST HAVE  
**Opis:** Użytkownik może rozpocząć sesję nauki ze swoimi fiszkami.

**Kryteria Akceptacji:**
- Przycisk "Rozpocznij naukę"
- Wyświetlanie jednej fiszki na raz
- Losowa kolejność fiszek
- Timer odliczający 1 minutę
- Minimum 1 fiszka do rozpoczęcia sesji

#### FR-LEARN-002: Wyświetlanie Fiszki
**Priorytet:** MUST HAVE  
**Opis:** System wyświetla fiszkę z możliwością odkrycia drugiej strony.

**Kryteria Akceptacji:**
- Wyświetlanie jednej strony fiszki (PL lub EN - losowo)
- Przycisk "Pokaż odpowiedź"
- Animacja odwracania fiszki
- Czytelna czcionka, duży rozmiar tekstu
- Responsywny design

#### FR-LEARN-003: Ocena Odpowiedzi
**Priorytet:** MUST HAVE  
**Opis:** Użytkownik może ocenić, czy znał odpowiedź.

**Kryteria Akceptacji:**
- Przyciski: "Znałem" i "Nie znałem"
- Zapisanie wyniku w bazie danych
- Przejście do kolejnej fiszki
- Licznik: X/Y fiszek w sesji

#### FR-LEARN-004: Timer Sesji
**Priorytet:** MUST HAVE  
**Opis:** Sesja nauki trwa maksymalnie 1 minutę.

**Kryteria Akceptacji:**
- Widoczny timer odliczający czas
- Automatyczne zakończenie po 1 minucie
- Możliwość wcześniejszego zakończenia
- Podsumowanie sesji po zakończeniu
- Zapisanie postępu

#### FR-LEARN-005: Podsumowanie Sesji
**Priorytet:** SHOULD HAVE  
**Opis:** Po zakończeniu sesji użytkownik widzi podsumowanie.

**Kryteria Akceptacji:**
- Liczba przejrzanych fiszek
- Liczba poprawnych odpowiedzi
- Liczba błędnych odpowiedzi
- Przycisk "Rozpocznij kolejną sesję"
- Przycisk "Powrót do listy fiszek"

---

## 3. Wymagania Niefunkcjonalne

### 3.1 Bezpieczeństwo

#### NFR-SEC-001: Hashowanie Haseł
**Priorytet:** MUST HAVE  
**Opis:** Hasła użytkowników muszą być bezpiecznie przechowywane.
- Algorytm: Bcrypt lub Argon2
- Salt: unikalny dla każdego użytkownika
- Brak możliwości odzyskania hasła w plain text

#### NFR-SEC-002: JWT Token
**Priorytet:** MUST HAVE  
**Opis:** Autentykacja oparta na JWT.
- Access token: 15 minut ważności
- Refresh token: 7 dni ważności
- Podpisane kluczem prywatnym
- HTTPS only

#### NFR-SEC-003: Row Level Security (RLS)
**Priorytet:** MUST HAVE  
**Opis:** Izolacja danych między użytkownikami na poziomie bazy.
- Polityki RLS dla wszystkich tabel
- Użytkownik widzi tylko swoje dane
- Testy penetracyjne przed wdrożeniem

#### NFR-SEC-004: Walidacja Danych
**Priorytet:** MUST HAVE  
**Opis:** Wszystkie dane wejściowe muszą być walidowane.
- Walidacja na frontendzie (UX)
- Walidacja na backendzie (bezpieczeństwo)
- Sanityzacja danych przed zapisem
- Ochrona przed SQL Injection (parametryzowane zapytania)
- Ochrona przed XSS

#### NFR-SEC-005: Rate Limiting
**Priorytet:** MUST HAVE  
**Opis:** Ochrona przed atakami brute-force.
- Login: max 5 prób/minutę
- Rejestracja: max 3 konta/godzinę z jednego IP
- API: max 100 requestów/minutę na użytkownika

### 3.2 Wydajność

#### NFR-PERF-001: Czas Odpowiedzi API
**Priorytet:** SHOULD HAVE  
**Opis:** API powinno odpowiadać szybko.
- 95% requestów < 500ms
- 99% requestów < 1s
- Timeout: 30s dla generowania fiszek

#### NFR-PERF-002: Czas Ładowania Strony
**Priorytet:** SHOULD HAVE  
**Opis:** Strona powinna ładować się szybko.
- First Contentful Paint < 1.5s
- Time to Interactive < 3s
- Lazy loading dla obrazów

### 3.3 Skalowalność

#### NFR-SCALE-001: Liczba Użytkowników
**Priorytet:** COULD HAVE  
**Opis:** System powinien obsłużyć rosnącą liczbę użytkowników.
- MVP: 100 jednoczesnych użytkowników
- Przyszłość: 10,000+ użytkowników
- Architektura umożliwiająca skalowanie

### 3.4 Dostępność

#### NFR-AVAIL-001: Uptime
**Priorytet:** SHOULD HAVE  
**Opis:** Aplikacja powinna być dostępna.
- Cel: 99% uptime
- Monitoring: health checks co 5 minut
- Alerting przy downtime

### 3.5 Użyteczność

#### NFR-UX-001: Responsywność
**Priorytet:** MUST HAVE  
**Opis:** Aplikacja działa na różnych urządzeniach.
- Desktop: 1920x1080 i więcej
- Tablet: 768x1024
- Mobile: 375x667 i więcej

#### NFR-UX-002: Przeglądarki
**Priorytet:** MUST HAVE  
**Opis:** Wsparcie dla popularnych przeglądarek.
- Chrome (ostatnie 2 wersje)
- Firefox (ostatnie 2 wersje)
- Safari (ostatnie 2 wersje)
- Edge (ostatnie 2 wersje)

#### NFR-UX-003: Języki
**Priorytet:** MUST HAVE  
**Opis:** Interfejs w języku polskim.
- Wszystkie teksty UI po polsku
- Komunikaty błędów po polsku
- Fiszki: Polski ↔ Angielski

---

## 4. Architektura Techniczna

### 4.1 Stack Technologiczny

#### Frontend
- **Framework:** Next.js 14 (App Router)
  - React 18.3 (stabilna wersja, szeroka kompatybilność)
  - TypeScript 5
  - Server Components dla optymalnej wydajności
- **Styling:** TailwindCSS 3.4
- **UI Components:** Shadcn/ui
  - Gotowe, dostępne komponenty
  - Customizable z TailwindCSS
  - Built-in accessibility
- **Form Validation:** Zod + React Hook Form
- **State Management:** Zustand (jeśli potrzeba)
- **HTTP Client:** Supabase Client SDK

**Uzasadnienie:**
- Next.js 14 zapewnia najlepszy DX dla full-stack development
- React 18.3 jest stabilny i ma pełne wsparcie ekosystemu
- Shadcn/ui przyspiesza development UI o ~1 tydzień
- Server Components redukują bundle size

#### Backend
- **BaaS:** Supabase
  - PostgreSQL 15 (managed)
  - Auto-generated REST API
  - Real-time subscriptions
  - Built-in Authentication (JWT)
  - Row Level Security (RLS)
  - Edge Functions (Deno) dla custom logic
- **AI Integration:** OpenRouter.ai
  - Dostęp do wielu modeli AI (GPT-4, Claude, etc.)
  - Fallback między modelami
  - Pay-per-use pricing

**Uzasadnienie:**
- Supabase eliminuje potrzebę budowania własnego backendu (oszczędność ~2-3 tygodni)
- RLS zapewnia bezpieczeństwo na poziomie bazy danych
- OpenRouter.ai daje flexibility w wyborze modeli AI

#### Database
- **DBMS:** PostgreSQL 15 (via Supabase)
- **ORM:** Supabase Client (TypeScript)
- **Migrations:** Supabase CLI
- **Backup:** Automatyczne (Supabase)

**Schema:**
- Users (via Supabase Auth)
- Flashcards
- Learning_Progress

#### DevOps
- **Version Control:** Git + GitHub
- **CI/CD:** GitHub Actions
  - Automated testing
  - Linting (ESLint, Prettier)
  - Type checking (TypeScript)
  - Build verification
- **Hosting:**
  - **Frontend:** Vercel (Next.js native platform)
    - Automatic deployments
    - Edge network (CDN)
    - Preview deployments
    - Zero configuration
  - **Backend:** Supabase Cloud
    - Managed PostgreSQL
    - Auto-scaling
    - Built-in monitoring
- **Monitoring:**
  - Sentry (error tracking)
  - Vercel Analytics (performance)
  - Supabase Dashboard (database metrics)
- **Environment Management:**
  - Development: Local Supabase + Vercel Dev
  - Staging: Supabase Staging + Vercel Preview
  - Production: Supabase Production + Vercel Production

**Koszty (miesięcznie):**
- MVP (0-500 users): $0-10
  - Vercel Hobby: $0
  - Supabase Free: $0
  - OpenRouter.ai: $0-10
- Growth (500-5000 users): $45-75
  - Vercel Pro: $20
  - Supabase Pro: $25
  - OpenRouter.ai: $20-30
- Scale (5000-20000 users): $145-275
  - Vercel Pro: $20
  - Supabase Pro: $25
  - OpenRouter.ai: $100-200
  - CDN/Additional: $0-30

**Alternatywny Stack (jeśli preferowany):**
- Frontend: Astro 5 + React 18.3 (dla maksymalnej wydajności)
- Hosting: DigitalOcean App Platform (dla większej kontroli)
- Szczegóły w: `.ai/tech-stack-analysis.md`



### 4.3 Model Danych

```mermaid
erDiagram
    Users ||--o{ Flashcards : creates
    Users ||--o{ LearningProgress : tracks
    Flashcards ||--o{ LearningProgress : has
    
    Users {
        uuid id PK
        string email UK
        string password_hash
        timestamp created_at
        timestamp updated_at
    }
    
    Flashcards {
        uuid id PK
        uuid user_id FK
        text polish_text
        text english_text
        enum status "active|archived|pending"
        timestamp created_at
        timestamp updated_at
    }
    
    LearningProgress {
        uuid id PK
        uuid user_id FK
        uuid flashcard_id FK
        int correct_count
        int incorrect_count
        timestamp last_reviewed
        timestamp created_at
    }
```

### 4.3.1 Szczegóły Tabel

#### Uwaga: Tabela Users
**Supabase zarządza tabelą użytkowników automatycznie** poprzez `auth.users`. Nie trzeba tworzyć własnej tabeli users.
- Autentykacja: Supabase Auth (built-in)
- Hasła: Automatycznie hashowane (bcrypt)
- JWT: Automatycznie generowane
- Email verification: Opcjonalne (można włączyć w dashboard)

Jeśli potrzebujemy dodatkowych danych użytkownika (np. preferencje), tworzymy tabelę `profiles`:

```sql
-- Opcjonalna tabela dla dodatkowych danych użytkownika
CREATE TABLE profiles (
    id UUID PRIMARY KEY REFERENCES auth.users(id) ON DELETE CASCADE,
    display_name TEXT,
    preferences JSONB DEFAULT '{}',
    created_at TIMESTAMPTZ DEFAULT NOW(),
    updated_at TIMESTAMPTZ DEFAULT NOW()
);

-- RLS Policies
ALTER TABLE profiles ENABLE ROW LEVEL SECURITY;

CREATE POLICY "Users can view own profile"
ON profiles FOR SELECT
USING (auth.uid() = id);

CREATE POLICY "Users can update own profile"
ON profiles FOR UPDATE
USING (auth.uid() = id);

CREATE POLICY "Users can insert own profile"
ON profiles FOR INSERT
WITH CHECK (auth.uid() = id);

-- Trigger do automatycznego tworzenia profilu po rejestracji
CREATE OR REPLACE FUNCTION public.handle_new_user()
RETURNS TRIGGER AS $$
BEGIN
    INSERT INTO public.profiles (id)
    VALUES (NEW.id);
    RETURN NEW;
END;
$$ LANGUAGE plpgsql SECURITY DEFINER;

CREATE TRIGGER on_auth_user_created
    AFTER INSERT ON auth.users
    FOR EACH ROW
    EXECUTE FUNCTION public.handle_new_user();
```

#### Tabela: Flashcards
```sql
CREATE TABLE flashcards (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID NOT NULL REFERENCES auth.users(id) ON DELETE CASCADE,
    polish_text TEXT NOT NULL,
    english_text TEXT NOT NULL,
    status TEXT DEFAULT 'active' CHECK (status IN ('pending', 'active', 'archived')),
    created_at TIMESTAMPTZ DEFAULT NOW(),
    updated_at TIMESTAMPTZ DEFAULT NOW()
);

-- Indeksy dla wydajności
CREATE INDEX idx_flashcards_user_id ON flashcards(user_id);
CREATE INDEX idx_flashcards_status ON flashcards(status);
CREATE INDEX idx_flashcards_user_status ON flashcards(user_id, status);

-- Trigger do automatycznej aktualizacji updated_at
CREATE OR REPLACE FUNCTION update_updated_at_column()
RETURNS TRIGGER AS $$
BEGIN
    NEW.updated_at = NOW();
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER update_flashcards_updated_at
    BEFORE UPDATE ON flashcards
    FOR EACH ROW
    EXECUTE FUNCTION update_updated_at_column();

-- RLS Policies
ALTER TABLE flashcards ENABLE ROW LEVEL SECURITY;

CREATE POLICY "Users can view own flashcards"
ON flashcards FOR SELECT
USING (auth.uid() = user_id);

CREATE POLICY "Users can insert own flashcards"
ON flashcards FOR INSERT
WITH CHECK (auth.uid() = user_id);

CREATE POLICY "Users can update own flashcards"
ON flashcards FOR UPDATE
USING (auth.uid() = user_id);

CREATE POLICY "Users can delete own flashcards"
ON flashcards FOR DELETE
USING (auth.uid() = user_id);
```

#### Tabela: Learning_Progress
```sql
CREATE TABLE learning_progress (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID NOT NULL REFERENCES auth.users(id) ON DELETE CASCADE,
    flashcard_id UUID NOT NULL REFERENCES flashcards(id) ON DELETE CASCADE,
    correct_count INT DEFAULT 0 CHECK (correct_count >= 0),
    incorrect_count INT DEFAULT 0 CHECK (incorrect_count >= 0),
    last_reviewed TIMESTAMPTZ,
    created_at TIMESTAMPTZ DEFAULT NOW(),
    updated_at TIMESTAMPTZ DEFAULT NOW(),
    UNIQUE(user_id, flashcard_id)
);

-- Indeksy dla wydajności
CREATE INDEX idx_learning_progress_user_id ON learning_progress(user_id);
CREATE INDEX idx_learning_progress_flashcard_id ON learning_progress(flashcard_id);
CREATE INDEX idx_learning_progress_last_reviewed ON learning_progress(last_reviewed);

-- Trigger do automatycznej aktualizacji updated_at
CREATE TRIGGER update_learning_progress_updated_at
    BEFORE UPDATE ON learning_progress
    FOR EACH ROW
    EXECUTE FUNCTION update_updated_at_column();

-- RLS Policies
ALTER TABLE learning_progress ENABLE ROW LEVEL SECURITY;

CREATE POLICY "Users can view own progress"
ON learning_progress FOR SELECT
USING (auth.uid() = user_id);

CREATE POLICY "Users can insert own progress"
ON learning_progress FOR INSERT
WITH CHECK (auth.uid() = user_id);

CREATE POLICY "Users can update own progress"
ON learning_progress FOR UPDATE
USING (auth.uid() = user_id);

CREATE POLICY "Users can delete own progress"
ON learning_progress FOR DELETE
USING (auth.uid() = user_id);
```

### 4.3.2 Kompletny Skrypt Migracji dla Supabase

```sql
-- ============================================
-- FLASHCARDS APP - SUPABASE MIGRATION
-- ============================================
-- Ten skrypt tworzy wszystkie tabele i polityki RLS
-- Uruchom w Supabase SQL Editor

-- 1. Włącz rozszerzenia (jeśli potrzeba)
CREATE EXTENSION IF NOT EXISTS "uuid-ossp";

-- 2. Funkcja pomocnicza do aktualizacji updated_at
CREATE OR REPLACE FUNCTION update_updated_at_column()
RETURNS TRIGGER AS $$
BEGIN
    NEW.updated_at = NOW();
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

-- 3. Tabela Profiles (opcjonalna - dla dodatkowych danych użytkownika)
CREATE TABLE IF NOT EXISTS profiles (
    id UUID PRIMARY KEY REFERENCES auth.users(id) ON DELETE CASCADE,
    display_name TEXT,
    preferences JSONB DEFAULT '{}',
    created_at TIMESTAMPTZ DEFAULT NOW(),
    updated_at TIMESTAMPTZ DEFAULT NOW()
);

ALTER TABLE profiles ENABLE ROW LEVEL SECURITY;

CREATE POLICY "Users can view own profile"
ON profiles FOR SELECT
USING (auth.uid() = id);

CREATE POLICY "Users can update own profile"
ON profiles FOR UPDATE
USING (auth.uid() = id);

CREATE POLICY "Users can insert own profile"
ON profiles FOR INSERT
WITH CHECK (auth.uid() = id);

-- Trigger do automatycznego tworzenia profilu
CREATE OR REPLACE FUNCTION public.handle_new_user()
RETURNS TRIGGER AS $$
BEGIN
    INSERT INTO public.profiles (id)
    VALUES (NEW.id);
    RETURN NEW;
END;
$$ LANGUAGE plpgsql SECURITY DEFINER;

CREATE TRIGGER on_auth_user_created
    AFTER INSERT ON auth.users
    FOR EACH ROW
    EXECUTE FUNCTION public.handle_new_user();

-- 4. Tabela Flashcards
CREATE TABLE IF NOT EXISTS flashcards (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID NOT NULL REFERENCES auth.users(id) ON DELETE CASCADE,
    polish_text TEXT NOT NULL,
    english_text TEXT NOT NULL,
    status TEXT DEFAULT 'active' CHECK (status IN ('pending', 'active', 'archived')),
    created_at TIMESTAMPTZ DEFAULT NOW(),
    updated_at TIMESTAMPTZ DEFAULT NOW()
);

CREATE INDEX IF NOT EXISTS idx_flashcards_user_id ON flashcards(user_id);
CREATE INDEX IF NOT EXISTS idx_flashcards_status ON flashcards(status);
CREATE INDEX IF NOT EXISTS idx_flashcards_user_status ON flashcards(user_id, status);

CREATE TRIGGER update_flashcards_updated_at
    BEFORE UPDATE ON flashcards
    FOR EACH ROW
    EXECUTE FUNCTION update_updated_at_column();

ALTER TABLE flashcards ENABLE ROW LEVEL SECURITY;

CREATE POLICY "Users can view own flashcards"
ON flashcards FOR SELECT
USING (auth.uid() = user_id);

CREATE POLICY "Users can insert own flashcards"
ON flashcards FOR INSERT
WITH CHECK (auth.uid() = user_id);

CREATE POLICY "Users can update own flashcards"
ON flashcards FOR UPDATE
USING (auth.uid() = user_id);

CREATE POLICY "Users can delete own flashcards"
ON flashcards FOR DELETE
USING (auth.uid() = user_id);

-- 5. Tabela Learning Progress
CREATE TABLE IF NOT EXISTS learning_progress (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID NOT NULL REFERENCES auth.users(id) ON DELETE CASCADE,
    flashcard_id UUID NOT NULL REFERENCES flashcards(id) ON DELETE CASCADE,
    correct_count INT DEFAULT 0 CHECK (correct_count >= 0),
    incorrect_count INT DEFAULT 0 CHECK (incorrect_count >= 0),
    last_reviewed TIMESTAMPTZ,
    created_at TIMESTAMPTZ DEFAULT NOW(),
    updated_at TIMESTAMPTZ DEFAULT NOW(),
    UNIQUE(user_id, flashcard_id)
);

CREATE INDEX IF NOT EXISTS idx_learning_progress_user_id ON learning_progress(user_id);
CREATE INDEX IF NOT EXISTS idx_learning_progress_flashcard_id ON learning_progress(flashcard_id);
CREATE INDEX IF NOT EXISTS idx_learning_progress_last_reviewed ON learning_progress(last_reviewed);

CREATE TRIGGER update_learning_progress_updated_at
    BEFORE UPDATE ON learning_progress
    FOR EACH ROW
    EXECUTE FUNCTION update_updated_at_column();

ALTER TABLE learning_progress ENABLE ROW LEVEL SECURITY;

CREATE POLICY "Users can view own progress"
ON learning_progress FOR SELECT
USING (auth.uid() = user_id);

CREATE POLICY "Users can insert own progress"
ON learning_progress FOR INSERT
WITH CHECK (auth.uid() = user_id);

CREATE POLICY "Users can update own progress"
ON learning_progress FOR UPDATE
USING (auth.uid() = user_id);

CREATE POLICY "Users can delete own progress"
ON learning_progress FOR DELETE
USING (auth.uid() = user_id);

-- 6. Funkcje pomocnicze (opcjonalne)

-- Funkcja do pobierania statystyk użytkownika
CREATE OR REPLACE FUNCTION get_user_stats(user_uuid UUID)
RETURNS TABLE (
    total_flashcards BIGINT,
    active_flashcards BIGINT,
    archived_flashcards BIGINT,
    total_reviews BIGINT,
    correct_reviews BIGINT,
    incorrect_reviews BIGINT
) AS $$
BEGIN
    RETURN QUERY
    SELECT
        COUNT(f.id) as total_flashcards,
        COUNT(f.id) FILTER (WHERE f.status = 'active') as active_flashcards,
        COUNT(f.id) FILTER (WHERE f.status = 'archived') as archived_flashcards,
        COALESCE(SUM(lp.correct_count + lp.incorrect_count), 0) as total_reviews,
        COALESCE(SUM(lp.correct_count), 0) as correct_reviews,
        COALESCE(SUM(lp.incorrect_count), 0) as incorrect_reviews
    FROM flashcards f
    LEFT JOIN learning_progress lp ON f.id = lp.flashcard_id
    WHERE f.user_id = user_uuid;
END;
$$ LANGUAGE plpgsql SECURITY DEFINER;

-- 7. Seed data dla testów (opcjonalne - usuń w produkcji)
-- Uwaga: Wymaga istniejącego użytkownika w auth.users
/*
INSERT INTO flashcards (user_id, polish_text, english_text, status) VALUES
    ('YOUR_USER_UUID', 'Witaj', 'Hello', 'active'),
    ('YOUR_USER_UUID', 'Jak się masz?', 'How are you?', 'active'),
    ('YOUR_USER_UUID', 'Dziękuję', 'Thank you', 'active');
*/

-- ============================================
-- KONIEC MIGRACJI
-- ============================================
```

### 4.3.3 Testowanie RLS Policies

```sql
-- Test 1: Sprawdź czy RLS jest włączony
SELECT tablename, rowsecurity
FROM pg_tables
WHERE schemaname = 'public';

-- Test 2: Sprawdź polityki RLS
SELECT schemaname, tablename, policyname, permissive, roles, cmd, qual
FROM pg_policies
WHERE schemaname = 'public';

-- Test 3: Testuj jako użytkownik (w Supabase Client)
-- Użytkownik powinien widzieć tylko swoje dane
SELECT * FROM flashcards; -- Powinno zwrócić tylko fiszki użytkownika
SELECT * FROM learning_progress; -- Powinno zwrócić tylko postęp użytkownika

-- Test 4: Próba dostępu do cudzych danych (powinno zwrócić 0 wierszy)
-- Ten test wymaga dwóch użytkowników
```

### 4.4 API Endpoints

#### Authentication
```
POST   /api/auth/register
POST   /api/auth/login
POST   /api/auth/refresh
PUT    /api/auth/change-password
DELETE /api/auth/delete-account
GET    /api/auth/me
```

#### Flashcards
```
POST   /api/flashcards/generate        # Generuj fiszki z tekstu
GET    /api/flashcards                 # Lista fiszek użytkownika
GET    /api/flashcards/{id}            # Szczegóły fiszki
PATCH  /api/flashcards/{id}            # Aktualizacja (status)
DELETE /api/flashcards/{id}            # Usunięcie fiszki
POST   /api/flashcards/{id}/accept     # Akceptacja fiszki (pending → active)
POST   /api/flashcards/{id}/archive    # Archiwizacja fiszki
POST   /api/flashcards/{id}/restore    # Przywrócenie z archiwum
```

#### Learning
```
GET    /api/learning/session           # Rozpocznij sesję (pobierz fiszki)
POST   /api/learning/answer            # Zapisz odpowiedź
GET    /api/learning/progress          # Postęp użytkownika
GET    /api/learning/stats             # Statystyki (opcjonalne)
```

### 4.5 Przepływ Danych - Generowanie Fiszek

```mermaid
sequenceDiagram
    actor User
    participant UI as Frontend
    participant API as Backend API
    participant Trans as Translation API
    participant DB as Database
    
    User->>UI: 1. Wkleja tekst (max 500 znaków)
    UI->>UI: 2. Walidacja długości
    
    UI->>API: 3. POST /api/flashcards/generate<br/>{text, source_language}
    
    API->>API: 4. Podział tekstu na fragmenty
    
    loop Dla każdego fragmentu
        API->>Trans: 5. Tłumaczenie PL→EN lub EN→PL
        Trans-->>API: Przetłumaczony tekst
    end
    
    API->>DB: 6. Zapis fiszek (status: pending)
    DB-->>API: Utworzone fiszki
    
    API-->>UI: 7. Lista wygenerowanych fiszek
    
    User->>UI: 8. Akceptuje/odrzuca fiszki
    
    alt Akceptacja
        UI->>API: 9a. PATCH /api/flashcards/{id}<br/>{status: "active"}
        API->>DB: Aktualizacja statusu
    else Odrzucenie
        UI->>API: 9b. DELETE /api/flashcards/{id}
        API->>DB: Usunięcie fiszki
    end
    
    DB-->>API: Potwierdzenie
    API-->>UI: Sukces
    UI-->>User: 10. Fiszki gotowe do nauki
```

### 4.6 Przepływ Danych - Sesja Nauki

```mermaid
sequenceDiagram
    actor User
    participant UI as Frontend
    participant API as Backend API
    participant DB as Database
    
    User->>UI: 1. Klik "Rozpocznij naukę"
    
    UI->>API: 2. GET /api/learning/session
    API->>DB: Pobierz aktywne fiszki (RLS)
    DB-->>API: Lista fiszek użytkownika
    API-->>UI: Fiszki + timer start
    
    UI->>UI: 3. Start timer (60s)
    
    loop Dla każdej fiszki (lub do końca czasu)
        UI->>User: 4. Pokaż jedną stronę fiszki
        User->>UI: 5. Klik "Pokaż odpowiedź"
        UI->>User: 6. Animacja + druga strona
        User->>UI: 7. Ocena (Znałem/Nie znałem)
        
        UI->>API: 8. POST /api/learning/answer<br/>{flashcard_id, correct}
        API->>DB: Aktualizacja postępu
        DB-->>API: OK
    end
    
    alt Timer wygasł lub użytkownik zakończył
        UI->>API: 9. GET /api/learning/progress
        API->>DB: Pobierz statystyki sesji
        DB-->>API: Statystyki
        API-->>UI: Podsumowanie
        UI->>User: 10. Ekran podsumowania
    end
```

---

## 5. User Stories

### Epic 1: Zarządzanie Kontem

**US-001:** Jako nowy użytkownik, chcę się zarejestrować, aby móc korzystać z aplikacji.
- **Priorytet:** MUST HAVE
- **Story Points:** 3
- **Acceptance Criteria:**
  - Mogę wprowadzić email i hasło
  - System waliduje format email
  - System wymaga silnego hasła
  - Otrzymuję komunikat o sukcesie/błędzie
  - Po rejestracji jestem automatycznie zalogowany

**US-002:** Jako zarejestrowany użytkownik, chcę się zalogować, aby uzyskać dostęp do moich fiszek.
- **Priorytet:** MUST HAVE
- **Story Points:** 2
- **Acceptance Criteria:**
  - Mogę wprowadzić email i hasło
  - Po poprawnym logowaniu widzę dashboard
  - Sesja jest zachowana (refresh token)
  - Otrzymuję komunikat przy błędnych danych

**US-003:** Jako zalogowany użytkownik, chcę zmienić hasło, aby zwiększyć bezpieczeństwo konta.
- **Priorytet:** MUST HAVE
- **Story Points:** 2
- **Acceptance Criteria:**
  - Mogę wprowadzić stare i nowe hasło
  - System weryfikuje stare hasło
  - Nowe hasło musi spełniać wymagania
  - Po zmianie jestem wylogowany

**US-004:** Jako użytkownik, chcę usunąć konto, aby moje dane zostały trwale usunięte.
- **Priorytet:** MUST HAVE
- **Story Points:** 3
- **Acceptance Criteria:**
  - Widzę ostrzeżenie o trwałym usunięciu
  - Muszę potwierdzić hasłem
  - Wszystkie moje dane są usuwane
  - Jestem przekierowany na stronę główną

### Epic 2: Tworzenie Fiszek

**US-005:** Jako użytkownik, chcę wkleić tekst, aby system wygenerował z niego fiszki.
- **Priorytet:** MUST HAVE
- **Story Points:** 5
- **Acceptance Criteria:**
  - Mogę wkleić tekst do 500 znaków
  - Widzę licznik znaków
  - System wykrywa język (PL/EN)
  - Otrzymuję listę wygenerowanych fiszek
  - Widzę loader podczas generowania

**US-006:** Jako użytkownik, chcę przejrzeć wygenerowane fiszki, aby zdecydować które zachować.
- **Priorytet:** MUST HAVE
- **Story Points:** 3
- **Acceptance Criteria:**
  - Widzę listę fiszek z obu stronami
  - Mogę zaakceptować każdą fiszkę osobno
  - Mogę odrzucić każdą fiszkę osobno
  - Mogę zaakceptować/odrzucić wszystkie naraz
  - Zaakceptowane fiszki trafiają do mojej kolekcji

### Epic 3: Zarządzanie Fiszkami

**US-007:** Jako użytkownik, chcę przeglądać moje fiszki, aby wiedzieć co mam do nauki.
- **Priorytet:** MUST HAVE
- **Story Points:** 2
- **Acceptance Criteria:**
  - Widzę listę wszystkich aktywnych fiszek
  - Fiszki są posortowane (najnowsze na górze)
  - Widzę obie strony każdej fiszki
  - Widzę licznik wszystkich fiszek
  - Lista jest paginowana (20/stronę)

**US-008:** Jako użytkownik, chcę usunąć fiszkę, której już nie potrzebuję.
- **Priorytet:** MUST HAVE
- **Story Points:** 1
- **Acceptance Criteria:**
  - Widzę przycisk "Usuń" przy każdej fiszce
  - Muszę potwierdzić usunięcie
  - Fiszka znika z listy
  - Otrzymuję komunikat o sukcesie

**US-009:** Jako użytkownik, chcę archiwizować fiszki, które już opanowałem.
- **Priorytet:** SHOULD HAVE
- **Story Points:** 2
- **Acceptance Criteria:**
  - Widzę przycisk "Archiwizuj" przy każdej fiszce
  - Zarchiwizowana fiszka znika z aktywnej listy
  - Mogę przeglądać archiwum w osobnej zakładce
  - Mogę przywrócić fiszkę z archiwum

### Epic 4: Nauka

**US-010:** Jako użytkownik, chcę rozpocząć sesję nauki, aby uczyć się moich fiszek.
- **Priorytet:** MUST HAVE
- **Story Points:** 5
- **Acceptance Criteria:**
  - Widzę przycisk "Rozpocznij naukę"
  - Sesja trwa maksymalnie 1 minutę
  - Widzę timer odliczający czas
  - Fiszki są wyświetlane w losowej kolejności
  - Mogę wcześniej zakończyć sesję

**US-011:** Jako użytkownik, chcę zobaczyć fiszkę i sprawdzić czy znam odpowiedź.
- **Priorytet:** MUST HAVE
- **Story Points:** 3
- **Acceptance Criteria:**
  - Widzę jedną stronę fiszki (PL lub EN - losowo)
  - Mogę kliknąć "Pokaż odpowiedź"
  - Fiszka się odwraca z animacją
  - Widzę drugą stronę fiszki
  - Mogę ocenić czy znałem odpowiedź

**US-012:** Jako użytkownik, chcę ocenić czy znałem odpowiedź, aby system śledził mój postęp.
- **Priorytet:** MUST HAVE
- **Story Points:** 2
- **Acceptance Criteria:**
  - Widzę przyciski "Znałem" i "Nie znałem"
  - Po kliknięciu przechodzę do kolejnej fiszki
  - Widzę licznik: X/Y fiszek w sesji
  - Moja odpowiedź jest zapisywana

**US-013:** Jako użytkownik, chcę zobaczyć podsumowanie sesji, aby wiedzieć jak mi poszło.
- **Priorytet:** SHOULD HAVE
- **Story Points:** 2
- **Acceptance Criteria:**
  - Po zakończeniu sesji widzę podsumowanie
  - Widzę liczbę przejrzanych fiszek
  - Widzę liczbę poprawnych/błędnych odpowiedzi
  - Mogę rozpocząć kolejną sesję
  - Mogę wrócić do listy fiszek

---

## 6. Wireframes i UI/UX

### 6.1 Ekran Logowania/Rejestracji
```
┌─────────────────────────────────────────┐
│         Aplikacja Fiszek                │
│                                         │
│  ┌───────────────────────────────────┐ │
│  │  Email                            │ │
│  │  [____________________________]   │ │
│  │                                   │ │
│  │  Hasło                            │ │
│  │  [____________________________]   │ │
│  │                                   │ │
│  │  [ Zaloguj się ]                  │ │
│  │                                   │ │
│  │  Nie masz konta? [Zarejestruj]   │ │
│  └───────────────────────────────────┘ │
└─────────────────────────────────────────┘
```

### 6.2 Dashboard - Generowanie Fiszek
```
┌─────────────────────────────────────────┐
│  [Logo] Fiszki    [Moje Fiszki] [Wyloguj]│
├─────────────────────────────────────────┤
│                                         │
│  Wklej tekst do nauki (max 500 znaków) │
│  ┌───────────────────────────────────┐ │
│  │                                   │ │
│  │  [Pole tekstowe]                  │ │
│  │                                   │ │
│  │                                   │ │
│  └───────────────────────────────────┘ │
│  Znaki: 0/500                           │
│                                         │
│  [ Generuj fiszki ]                     │
│                                         │
└─────────────────────────────────────────┘
```

### 6.3 Akceptacja Wygenerowanych Fiszek
```
┌─────────────────────────────────────────┐
│  Wygenerowane fiszki (5)                │
├─────────────────────────────────────────┤
│  ┌───────────────────────────────────┐ │
│  │ PL: Witaj                         │ │
│  │ EN: Hello                         │ │
│  │         [✓ Akceptuj] [✗ Odrzuć]  │ │
│  └───────────────────────────────────┘ │
│                                         │
│  ┌───────────────────────────────────┐ │
│  │ PL: Jak się masz?                 │ │
│  │ EN: How are you?                  │ │
│  │         [✓ Akceptuj] [✗ Odrzuć]  │ │
│  └───────────────────────────────────┘ │
│                                         │
│  [Akceptuj wszystkie] [Odrzuć wszystkie]│
└─────────────────────────────────────────┘
```

### 6.4 Lista Moich Fiszek
```
┌─────────────────────────────────────────┐
│  [Logo] Fiszki    [Dodaj] [Archiwum]    │
├─────────────────────────────────────────┤
│  Moje fiszki (23)    [ Rozpocznij naukę ]│
├─────────────────────────────────────────┤
│  ┌───────────────────────────────────┐ │
│  │ Hello | Witaj                     │ │
│  │         [Archiwizuj] [Usuń]       │ │
│  └───────────────────────────────────┘ │
│                                         │
│  ┌───────────────────────────────────┐ │
│  │ How are you? | Jak się masz?      │ │
│  │         [Archiwizuj] [Usuń]       │ │
│  └───────────────────────────────────┘ │
│                                         │
│  [1] 2 3 ... 5 >                        │
└─────────────────────────────────────────┘
```

### 6.5 Sesja Nauki
```
┌─────────────────────────────────────────┐
│  Nauka                    ⏱️ 00:45       │
├─────────────────────────────────────────┤
│                                         │
│           Fiszka 3/10                   │
│                                         │
│  ┌───────────────────────────────────┐ │
│  │                                   │ │
│  │                                   │ │
│  │          Hello                    │ │
│  │                                   │ │
│  │                                   │ │
│  └───────────────────────────────────┘ │
│                                         │
│         [ Pokaż odpowiedź ]             │
│                                         │
│  [ Zakończ sesję ]                      │
│                                         │
└─────────────────────────────────────────┘
```

### 6.6 Sesja Nauki - Po Odkryciu
```
┌─────────────────────────────────────────┐
│  Nauka                    ⏱️ 00:42       │
├─────────────────────────────────────────┤
│                                         │
│           Fiszka 3/10                   │
│                                         │
│  ┌───────────────────────────────────┐ │
│  │         Hello                     │ │
│  │           ↕️                       │ │
│  │         Witaj                     │ │
│  └───────────────────────────────────┘ │
│                                         │
│    [ ✓ Znałem ]    [ ✗ Nie znałem ]    │
│                                         │
│  [ Zakończ sesję ]                      │
│                                         │
└─────────────────────────────────────────┘
```

### 6.7 Podsumowanie Sesji
```
┌─────────────────────────────────────────┐
│  Podsumowanie sesji                     │
├─────────────────────────────────────────┤
│                                         │
│           🎉 Świetna robota!            │
│                                         │
│  Przejrzane fiszki:        10           │
│  Poprawne odpowiedzi:       7           │
│  Błędne odpowiedzi:         3           │
│  Czas sesji:             1:00           │
│                                         │
│  [ Rozpocznij kolejną sesję ]           │
│  [ Powrót do listy fiszek ]             │
│                                         │
└─────────────────────────────────────────┘
```

---

## 7. Plan Implementacji

### 7.1 Harmonogram (4 tygodnie)

#### Tydzień 1: Fundament (Sprint 1)
**Cel:** Działająca autentykacja i podstawowa infrastruktura

**Backend:**
- [ ] Setup projektu ASP.NET Core 8
- [ ] Konfiguracja PostgreSQL + EF Core
- [ ] Implementacja modeli danych (Users, Flashcards, LearningProgress)
- [ ] Migracje bazy danych
- [ ] Konfiguracja RLS w PostgreSQL
- [ ] Implementacja JWT authentication
- [ ] Endpoints: `/api/auth/register`, `/api/auth/login`, `/api/auth/refresh`
- [ ] FluentValidation dla auth endpoints
- [ ] Unit testy dla auth service

**Frontend:**
- [ ] Setup projektu React + Vite + TypeScript
- [ ] Konfiguracja TailwindCSS
- [ ] Konfiguracja React Router
- [ ] Implementacja Auth Context
- [ ] Ekran rejestracji
- [ ] Ekran logowania
- [ ] Protected routes
- [ ] Axios interceptors dla JWT

**DevOps:**
- [ ] Setup GitHub repository
- [ ] GitHub Actions dla CI
- [ ] Docker Compose dla local development

**Deliverables:**
- Działająca rejestracja i logowanie
- JWT authentication
- Protected routes

---

#### Tydzień 2: Core Backend (Sprint 2)
**Cel:** API dla fiszek i integracja z Translation API

**Backend:**
- [ ] Implementacja FlashcardService
- [ ] CRUD endpoints dla fiszek
- [ ] Integracja z Translation API (MyMemory/LibreTranslate)
- [ ] Generator fiszek z tekstu
  - [ ] Podział tekstu na fragmenty
  - [ ] Wykrywanie języka
  - [ ] Tłumaczenie fragmentów
  - [ ] Tworzenie fiszek ze statusem "pending"
- [ ] Endpoints: `/api/flashcards/*`
- [ ] Walidacja danych wejściowych
- [ ] Error handling i logging
- [ ] Unit testy dla FlashcardService
- [ ] Integration testy dla API

**Database:**
- [ ] Testy RLS policies
- [ ] Optymalizacja indeksów
- [ ] Seed data dla testów

**Deliverables:**
- Działające API dla fiszek
- Generator fiszek z tekstu
- Testy pokrycia >80%

---

#### Tydzień 3: Frontend Core (Sprint 3)
**Cel:** Kompletny UI dla zarządzania fiszkami

**Frontend:**
- [ ] Dashboard - generowanie fiszek
  - [ ] Pole tekstowe z licznikiem znaków
  - [ ] Walidacja długości tekstu
  - [ ] Loader podczas generowania
  - [ ] Obsługa błędów
- [ ] Ekran akceptacji fiszek
  - [ ] Lista wygenerowanych fiszek
  - [ ] Przyciski akceptuj/odrzuć
  - [ ] Akcje masowe
- [ ] Lista moich fiszek
  - [ ] Wyświetlanie fiszek
  - [ ] Paginacja
  - [ ] Sortowanie
  - [ ] Pusty stan
- [ ] Zarządzanie fiszkami
  - [ ] Usuwanie fiszki (z potwierdzeniem)
  - [ ] Archiwizacja fiszki
  - [ ] Przywracanie z archiwum
- [ ] Archiwum (osobna zakładka)
- [ ] Responsywny design (mobile-first)

**State Management:**
- [ ] Context/Zustand dla fiszek
- [ ] Optymistyczne UI updates
- [ ] Cache invalidation

**Deliverables:**
- Kompletny UI dla zarządzania fiszkami
- Responsywny design
- Smooth UX

---

#### Tydzień 4: Nauka i Finalizacja (Sprint 4)
**Cel:** System nauki, zarządzanie kontem, deployment

**Backend:**
- [ ] LearningService
- [ ] Endpoints: `/api/learning/*`
- [ ] Logika sesji nauki
- [ ] Zapisywanie postępu
- [ ] Endpoints zarządzania kontem:
  - [ ] `/api/auth/change-password`
  - [ ] `/api/auth/delete-account`
  - [ ] `/api/auth/me`

**Frontend:**
- [ ] Interfejs nauki
  - [ ] Wyświetlanie fiszki
  - [ ] Animacja odwracania
  - [ ] Timer 1-minutowy
  - [ ] Przyciski oceny
  - [ ] Licznik fiszek
  - [ ] Przycisk zakończenia sesji
- [ ] Podsumowanie sesji
  - [ ] Statystyki
  - [ ] Akcje po sesji
- [ ] Zarządzanie kontem
  - [ ] Zmiana hasła
  - [ ] Usuwanie konta (z potwierdzeniem)
- [ ] Navbar z menu użytkownika
- [ ] Loading states i error boundaries

**Testing:**
- [ ] E2E testy (Playwright/Cypress)
- [ ] Testy bezpieczeństwa
- [ ] Testy RLS
- [ ] Performance testing
- [ ] Accessibility testing (WCAG 2.1 AA)

**DevOps:**
- [ ] Setup production environment
- [ ] Deploy backend (Azure/Railway)
- [ ] Deploy frontend (Vercel/Netlify)
- [ ] Setup production database (Supabase/Railway)
- [ ] Environment variables
- [ ] Monitoring i logging (Sentry)
- [ ] Health checks
- [ ] Backup strategy

**Documentation:**
- [ ] API documentation (Swagger)
- [ ] README.md
- [ ] User guide
- [ ] Deployment guide

**Deliverables:**
- Kompletny MVP w produkcji
- Dokumentacja
- Monitoring

---

### 7.2 Definition of Done

Zadanie jest uznane za ukończone gdy:
- [ ] Kod jest napisany i działa zgodnie z wymaganiami
- [ ] Unit testy są napisane i przechodzą (coverage >80%)
- [ ] Kod przeszedł code review
- [ ] Dokumentacja jest zaktualizowana
- [ ] Brak krytycznych bugów
- [ ] Spełnia wymagania bezpieczeństwa
- [ ] Spełnia wymagania wydajnościowe
- [ ] Działa na wszystkich wspieranych przeglądarkach
- [ ] Responsywny design działa poprawnie
- [ ] Merged do main branch

---

## 8. Ryzyka i Mitygacje

### 8.1 Ryzyka Techniczne

| ID | Ryzyko | Prawdopodobieństwo | Wpływ | Mitygacja |
|----|--------|-------------------|-------|-----------|
| R-001 | Limit API tłumaczeń | Średnie | Wysokie | - Użycie self-hosted LibreTranslate<br>- Cache tłumaczeń<br>- Fallback do innego API |
| R-002 | Niska jakość tłumaczeń | Wysokie | Średnie | - Możliwość edycji fiszek przez użytkownika<br>- Wybór najlepszego API (testy A/B)<br>- Feedback loop |
| R-003 | Problemy z RLS | Niskie | Krytyczne | - Dokładne testy przed wdrożeniem<br>- Penetration testing<br>- Code review przez security expert |
| R-004 | Wydajność bazy danych | Niskie | Średnie | - Odpowiednie indeksy<br>- Query optimization<br>- Connection pooling |
| R-005 | CORS issues | Średnie | Niskie | - Poprawna konfiguracja CORS<br>- Testy w różnych środowiskach |

### 8.2 Ryzyka Projektowe

| ID | Ryzyko | Prawdopodobieństwo | Wpływ | Mitygacja |
|----|--------|-------------------|-------|-----------|
| R-006 | Przekroczenie terminu | Średnie | Wysokie | - Priorytetyzacja MVP features<br>- Cięcie scope jeśli potrzeba<br>- Daily standups<br>- Tracking progress |
| R-007 | Scope creep | Wysokie | Średnie | - Jasno zdefiniowany MVP<br>- Odrzucanie feature requests<br>- Backlog dla v2.0 |
| R-008 | Brak zasobów | Niskie | Wysokie | - Realistyczny plan<br>- Buffer time w harmonogramie |
| R-009 | Problemy z hostingiem | Niskie | Średnie | - Wybór sprawdzonych providerów<br>- Backup plan (alternatywny hosting) |

### 8.3 Ryzyka Biznesowe

| ID | Ryzyko | Prawdopodobieństwo | Wpływ | Mitygacja |
|----|--------|-------------------|-------|-----------|
| R-010 | Brak adopcji użytkowników | Średnie | Wysokie | - User testing przed wdrożeniem<br>- Prosty onboarding<br>- Feedback loop |
| R-011 | Konkurencja | Wysokie | Niskie | - Fokus na MVP i szybkie wdrożenie<br>- Unikalna propozycja wartości |

---

## 9. Metryki Sukcesu

### 9.1 Metryki Techniczne

**Wydajność:**
- API response time: 95% < 500ms
- Page load time: < 3s
- Time to Interactive: < 3s
- Uptime: >99%

**Jakość:**
- Test coverage: >80%
- Zero critical bugs w produkcji
- Zero security vulnerabilities (high/critical)
- Lighthouse score: >90

**Bezpieczeństwo:**
- 100% requestów przez HTTPS
- RLS działa poprawnie (0 data leaks)
- Rate limiting aktywny
- Wszystkie hasła zahashowane

### 9.2 Metryki Produktowe

**Adopcja (po 1 miesiącu od wdrożenia):**
- 50+ zarejestrowanych użytkowników
- 30+ aktywnych użytkowników (DAU)
- 70% retention rate (7 dni)

**Engagement:**
- Średnio 3+ sesje nauki/użytkownik/tydzień
- Średnio 20+ fiszek/użytkownik
- 80% użytkowników generuje fiszki z tekstu

**Satysfakcja:**
- NPS (Net Promoter Score): >40
- 0 critical user complaints
- Średnia ocena: >4/5

### 9.3 Metryki Biznesowe

**Koszty:**
- Hosting: <$50/miesiąc
- Translation API: $0 (darmowy tier)
- Total cost: <$100/miesiąc

**ROI:**
- Time to market: 1 miesiąc
- Cost per user: <$2
- Break-even: 3 miesiące (przy założeniu monetyzacji)

---

## 10. Post-MVP Roadmap

### 10.1 Wersja 1.1 (Miesiąc 2)
- [ ] Spaced Repetition Algorithm (SM-2)
- [ ] Podstawowe statystyki (wykres postępu)
- [ ] Eksport/import fiszek (CSV)
- [ ] Dark mode
- [ ] Powiadomienia email (przypomnienia)

### 10.2 Wersja 1.2 (Miesiąc 3)
- [ ] Więcej języków (DE, FR, ES)
- [ ] Fiszki z obrazkami
- [ ] Fiszki audio (wymowa)
- [ ] Tagi i kategorie
- [ ] Wyszukiwanie fiszek

### 10.3 Wersja 2.0 (Miesiąc 4-6)
- [ ] Aplikacja mobilna (React Native)
- [ ] Gamifikacja (punkty, achievementy, streaks)
- [ ] Społeczność (udostępnianie zestawów)
- [ ] AI-powered recommendations
- [ ] Integracja z Anki
- [ ] Premium features (monetyzacja)

---

## 11. Załączniki

### 11.1 Słownik Pojęć

**Fiszka (Flashcard):** Dwustronna karta do nauki, zawierająca tekst w języku polskim z jednej strony i angielskim z drugiej.

**Sesja nauki:** Ograniczony czasowo (1 minuta) okres nauki, podczas którego użytkownik przegląda fiszki.

**RLS (Row Level Security):** Mechanizm bezpieczeństwa na poziomie bazy danych, który ogranicza dostęp do wierszy w tabeli na podstawie polityk.

**JWT (JSON Web Token):** Standard tokenu używany do bezpiecznej autentykacji i autoryzacji.

**MVP (Minimum Viable Product):** Minimalna wersja produktu z podstawowymi funkcjami, wystarczająca do walidacji pomysłu.

**Spaced Repetition:** Algorytm powtórek oparty na krzywej zapominania, optymalizujący proces zapamiętywania.

### 11.2 Referencje

**Podobne produkty:**
- Anki - https://apps.ankiweb.net/
- Quizlet - https://quizlet.com/
- Memrise - https://www.memrise.com/

**Dokumentacja techniczna:**
- ASP.NET Core: https://docs.microsoft.com/aspnet/core/
- React: https://react.dev/
- PostgreSQL RLS: https://www.postgresql.org/docs/current/ddl-rowsecurity.html
- JWT: https://jwt.io/

**Translation APIs:**
- MyMemory: https://mymemory.translated.net/doc/spec.php
- LibreTranslate: https://libretranslate.com/
- DeepL: https://www.deepl.com/docs-api

### 11.3 Kontakt

**Product Owner:** [Imię Nazwisko]  
**Tech Lead:** [Imię Nazwisko]  
**Email:** [email@example.com]  
**Slack:** #flashcards-mvp

---

## 12. Historia Zmian

| Wersja | Data | Autor | Zmiany |
|--------|------|-------|--------|
| 1.0 | 2025-11-02 | Product Team | Pierwsza wersja PRD |

---

**Koniec dokumentu**