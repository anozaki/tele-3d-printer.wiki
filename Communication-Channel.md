TODO Fill me out

Application -> Netty -> jSSC

## Netty

Printing Operation will look like the following:

GCodeObjectToPrinterGCode -> ObjectToString -> jSSC

Incoming Response:

jSSC -> StringToObject -> PrinterGCodeToAppGCode

### GCodeObjectToPrinterGCode

Since the application will internally normalize all g-code, the netty stack needs to have a special translation layer in place.

This layer will be customizable so other printers can be supported. Good example is G2 and G3 g-code, which some printer does not support. This layer can convert G2 and G3 g-code to multiple G1 extrusion g-code.

### ObjectToString

Deserialize the g-code object to string format. This string will get sent directly to jSSC.