# model-routing-governance v0.3.3

**Vorbereitung.** Dieser Stand dokumentiert die Vorbereitung (`NotEstablishedAtPreparation`). Installiere die Version erst nach Veröffentlichung des Tags und Prüfung der Archivsumme auf der [Release-Seite](https://github.com/hindermath/spec-kit-preset-model-routing-governance/releases).

**Preparation.** This record covers preparation only (`NotEstablishedAtPreparation`). Wait for the published tag and verify the archive digest on the [release page](https://github.com/hindermath/spec-kit-preset-model-routing-governance/releases) before installing.

[Versionsdaten / Version record](release-0.3.3-preparation.json) · [Deutsch](user-guide.md) · [English](user-guide.EN.md)

Änderungen seit v0.3.2 / Changes since v0.3.2

## Vor einer Wiederaufnahme

**Manuelle Prüfung durch die Laufsteuerung.** Der Resolver vergleicht Profil und Katalog. Er liefert `modelAccess=NotChecked`. Er prüft weder den Arbeitsordner noch die Gültigkeit eines Zugriffs. Halte den Start zurück, bis die zuständige Person oder die aufrufende Steuerung die folgenden externen Belege geprüft hat.

Vergleiche vor dem ersten Aufruf und nach jeder Wartezeit das gebundene Profil im tatsächlichen Arbeitsordner mit dem letzten geprüften Stand. Halte pro Rolle Versionen, ausführbaren Pfad, Dienststatus, Offline-Bestand, Zeitpunkt und Gültigkeit des unabhängigen Zugriffsbelegs fest. Verwende keine Zugangsdaten im Bericht. Eine Modellliste allein belegt den Zugriff nicht.

Bei einem Wechsel von Verzeichnis, Werkzeug oder Rolle sowie bei abgelaufenem Beleg melde den betroffenen Schritt und den fehlenden Nachweis. Nur abhängige Schritte warten. Führe für den Status keine Anmeldung, Modellanfrage oder Erneuerung aus. Prüfe als Gegenprobe dasselbe Profil mit fehlendem Werkzeug im neuen Ordner und mit abgelaufenem Zugriff. Beide Fälle müssen vor dem Aufruf auffallen.

## Before resuming

**Manual check by the run coordinator.** The resolver compares the profile and catalogue and returns `modelAccess=NotChecked`. It does not check the working directory or access expiry. Hold the start until the owner or calling coordinator has checked the following external evidence.

Before first use and after waiting, compare the bound profile in the actual working directory with the last verified state. Record versions, executable path, service status, offline inventory and the time and validity of independent access evidence per role. Exclude credentials. Model discovery alone does not establish access.

When the directory, tool or role changes or evidence expires, report the affected step and missing proof. Only dependent steps wait. Status must never log in, call a model or renew evidence. As negative checks use the same profile with a missing tool in the new directory and with expired access. Detect both before invocation.
