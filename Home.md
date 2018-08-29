# public class  
## ttfout class
* void setTruetype(truetypeClass *_ttf);

* void setSPIpin(uint8_t _cs, uint8_t _reset, uint8_t _dc);

* void setColor(uint16_t _inside, uint16_t _outline, uint16_t _background);

* uint8_t displayString(uint8_t start_x, uint8_t start_y, const char character[], uint8_t characterSize, uint8_t characterSpace);

* uint8_t displayString(uint8_t start_x, uint8_t start_y, const wchar_t character[], uint8_t characterSize, uint8_t characterSpace);

* uint8_t displayMonospaced(uint8_t start_x, uint8_t start_y, const char character[], uint8_t characterSize, uint8_t monospacedWidth);
