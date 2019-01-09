## PYACrashType
- [PYACrashTypeUnrecognizedSelector](#PYACrashTypeUnrecognizedSelector)
- [PYACrashTypeKVO](#PYACrashTypeKVO)
- [PYACrashTypeTimer](#PYACrashTypeTimer)
- [PYACrashTypeNotification](#PYACrashTypeNotification)
- [PYACrashTypeContainer](#PYACrashTypeContainer)
- [PYACrashTypeString](#PYACrashTypeString)

## <a id="PYACrashTypeUnrecognizedSelector"></a>PYACrashTypeUnrecognizedSelector
Protect your project not crash when exception for `unrecognized selector`<br>
**Note:** PYAegis will ignore to handle if the subclass has overrirde `forwardInvocation:`

## <a id="PYACrashTypeKVO"></a>PYACrashTypeKVO
## <a id="PYACrashTypeTimer"></a>PYACrashTypeTimer
PYAegis will auto `invalidate` and set to `nil` for `NSTimer`, when the target on the timer has released.

## <a id="PYACrashTypeNotification"></a>PYACrashTypeNotification

## <a id="PYACrashTypeContainer"></a>PYACrashTypeContainer
| PYACrashType | Protect Class Name | 
| :--- | :--- |
| PYACrashTypeContainer | [NSArray](https://github.com/Pluto-Y/PYAegis/wiki/NSArray) |
| PYACrashTypeContainer | [NSMutableArray](https://github.com/Pluto-Y/PYAegis/wiki/NSMutableArray) |
| PYACrashTypeContainer | [NSDictionary](https://github.com/Pluto-Y/PYAegis/wiki/NSDictionary) |
| PYACrashTypeContainer | [NSMutableDictionary](https://github.com/Pluto-Y/PYAegis/wiki/NSMutableDictionary) |
| PYACrashTypeContainer | [NSSet](https://github.com/Pluto-Y/PYAegis/wiki/NSSet) |
| PYACrashTypeContainer | [NSMutableSet](https://github.com/Pluto-Y/PYAegis/wiki/NSMutableSet) |
| PYACrashTypeContainer | [NSCountedSet](https://github.com/Pluto-Y/PYAegis/wiki/NSCountedSet) |

## <a id="PYACrashTypeString"></a>PYACrashTypeString
| PYACrashType | Protect Class Name | 
| :--- | :--- |
| PYACrashTypeString | [NSString](https://github.com/Pluto-Y/PYAegis/wiki/NSString) |
| PYACrashTypeString | [NSMutableString](https://github.com/Pluto-Y/PYAegis/wiki/NSMutableString) |
