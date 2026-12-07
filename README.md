# شرح الرسالة العضدية – Shaykh Muhammad al-Bardouni – Transkripte

Automatische Transkripte der YouTube-Playlist
[شرح الرسالة العضدية لعضد الدين الإيجي](https://www.youtube.com/playlist?list=PLwlXp17rLNq-8z20ETG3Bq6nPoLCquFSI)
(Kanal تقريب العلم الشرعي): Erläuterung der *al-Risala al-ʿAḍudiyya* von ʿAḍud al-Din al-Iji, dem Grundtext
des ʿIlm al-Waḍʿ, durch الشيخ محمد البردوني الحسيمي (Shaykh Muhammad al-Bardouni), 23 Lektionen, auf Arabisch.
- **23 Vorträge, rund 10.4 Stunden Audio (vollständig)**
- Transkribiert mit faster-whisper **large-v3** (Arabisch), Dezember 2026
- Nur für den privaten Gebrauch. Die Rechte an den Vorträgen liegen beim Sprecher bzw. Kanal.

## Aufbau

| Pfad | Inhalt |
|---|---|
| [INHALT.md](INHALT.md) | Alle Lektionen in Playlist-Reihenfolge, mit Links zu Text und Video |
| [vortraege/](vortraege/) | **Eine Datei pro Lektion**, `vortraege/<nr>-….md`. Durchsuchbar mit der GitHub-Suche. |
| [lesen/](lesen/) | Dieselben Texte in Sammeldateien zu je 10 Lektionen zum Durchlesen |
| [rohdaten/](rohdaten/) | Unveränderte Whisper-Ausgabe (JSON) mit Segment- und Wortzeiten |
| [werkzeuge/](werkzeuge/) | `whisper_modal.py` (Transkriptionsskript für Modal) und `repo-reihe.py` (erzeugt das Repo aus den Rohdaten) |
| [vortraege.json](vortraege.json) | Maschinenlesbare Liste: Nr., Titel, Video-ID, Dauer, Datei, Rohdaten |
| [CLAUDE.md](CLAUDE.md) | Hinweise für Claude, wie Fragen zur Reihe beantwortet werden sollen |

Jeder Absatz beginnt mit einem Zeitstempel, der direkt zur Stelle im YouTube-Video springt.
Die Dateinummer ist die Playlist-Position (= Lektion).

## Entstehung

- Audio: yt-dlp, `-x --audio-format mp3 --audio-quality 5`
- Transkription: faster-whisper, Modell large-v3, `compute_type="float16"`, auf Modal (modal.com) mit NVIDIA L4, bis zu 10 GPUs parallel
- Parameter: `language="ar"`, `beam_size=5`, `word_timestamps=True`, `condition_on_previous_text=False`,
  `vad_filter=False`, kein `initial_prompt`, `temperature` Standard
- Whisper setzt im Arabischen kaum Satzzeichen; die Absätze werden daher meist nach 120 s umbrochen.
- Entfernt (nur in `vortraege/` und `lesen/`, nicht in `rohdaten/`): typische Whisper-Erfindungen in Stille
  wie „ترجمة نانسي قنقر“ und „اشتركوا في القناة“.

## Hinweise zur Qualität

- Automatisch erzeugt, nicht korrekturgelesen, ohne Vokalzeichen (Tashkil). Namen, Fachbegriffe und Zitate
  sind gelegentlich fehlerhaft geschrieben; vorgelesener Grundtext wird teils ungenau wiedergegeben.
- Automatisch geprüft: Wörter pro Minute, Lücken, `avg_logprob`, erfundene Schlusszeilen, Wiederholungen.
  Es wurde nichts angehört.
