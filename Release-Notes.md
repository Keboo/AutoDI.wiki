## 2.1.1
- Improved API for interacting with AutoDI.Container.ContainerMap. Including removing mapped types and keys.
- Added a SetupMethodAttribute as an easy integration point for manipulating the generated container map.
- Lazy<T> and Func<T> will now automatically resolve if the type of T has been mapped.
- Added additional logging to make debugging easier.

## 2.1.0 
- Initial Release