# Zadanie 4.4

## Cztery pliki i ich nazwy w dwóch narzędziach z tabeli

| Plik w pętli | Spec Kit | Kiro |
| --- | --- | --- |
| `konstytucja.md` | `constitution.md` (`/speckit.constitution`) | `product.md`, `tech.md`, `structure.md` |
| `spec.md` | `spec.md` (`/speckit.specify`) | `requirements.md` |
| `plan.md` | `plan.md` (`/speckit.plan`) | `design.md` |
| `tasks.md` | `tasks.md` (`/speckit.tasks`) | `tasks.md` |

## Trzy poziomy SDD według Birgitty Böckeler

- **Spec-first** — przemyślana specyfikacja powstaje najpierw i jest używana w pracy z asystentem AI nad danym zadaniem.
- **Spec-anchored** — specyfikacja jest zachowywana także po zakończeniu zadania, aby dalej służyć do rozwijania i utrzymywania tej funkcji.
- **Spec-as-source** — specyfikacja staje się głównym plikiem źródłowym w czasie, a człowiek edytuje wyłącznie ją i nigdy nie dotyka kodu.

## Poziom mojego notatnika

Mój notatnik jest na poziomie **spec-first** (z jednym nawykiem ze *spec-anchored*): specyfikacja (`specs/001-notatnik/spec.md`) powstała przed kodem i pozostaje w repozytorium do sprawdzania oraz wprowadzania przyszłych zmian, ale kod w C# nadal jest utrzymywany i edytowany bezpośrednio obok niej.
