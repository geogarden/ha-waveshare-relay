## 1.2.0 — polska wersja Waveshare Relay

- Zsynchronizowano z [wersją 1.2.0 projektu Gr33n93](https://github.com/Gr33n93/ha-waveshare-relay/blob/7bd836c59e5f3cbc047cf652de2f43506bf747b2/docs/release-1.2.0.md).
- Poprawiono kodowanie czasu impulsu dla pymodbus 3.16.2. Integracja sprawdza kodowanie przed wysłaniem impulsu.
- Czujnik połączenia przechodzi w stan `off` po nieudanym odczycie. Przekaźniki są wtedy niedostępne do odzyskania łączności.
- Pierwszy odczyt statystyk pojawia się od razu, kolejne mają limit jednej aktualizacji na minutę.
- Uzupełniono polskie komunikaty błędów. Tryby kanału nadal mają wartości `switch` i `pulse`, a stan testu `idle` i `running`.

Zaktualizuj integrację przez HACS i uruchom ponownie Home Assistant.
