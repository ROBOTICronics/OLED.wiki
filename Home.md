## U8g2: **Libreria per display monocromatici**, _versione 2_

U8g2 è una libreria grafica monocromatica per dispositivi embedded. U8g2 supporta OLED monocromatiche e LCD, che includono i seguenti controller:
SSD1305, SSD1306, SSD1309, SSD1322, SSD1325, SSD1327, SSD1329, SSD1606, SSD1607, SH1106, SH1107, SH1108, SH1122, T6963, RA8835, LC7981, PC , UC1601, UC1604, UC1608, UC1610, UC1611, UC1701, ST7565, ST7567, ST7588, ST75256, NT7534, IST3020, ST7920, LD7032, KS0108, SED1520, SBN1661, IL3820, MAX7219 (vedi qui per un elenco completo).

La libreria Arduino U8g2 può essere installata dal gestore della libreria dell'IDE di Arduino. U8g2 include anche la libreria U8x8.

    **U8g2**
        Include tutte le procedure grafiche (disegno linea / riquadro / cerchio).
        Supporta molti caratteri. (Quasi) nessuna restrizione sull'altezza del carattere.
        Richiede un po 'di memoria nel microcontrollore per il rendering del display.
    **U8x8**
        Dispositivo di solo output di testo (carattere).
        Sono consentiti solo i caratteri che si adattano a una griglia di 8x8 pixel.
        Scrive direttamente sul display. Nessun buffer nel microcontrollore richiesto.
