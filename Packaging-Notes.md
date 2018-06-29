Old packaging wiki entry - [Link](https://fedoraproject.org/w/index.php?title=How_to_create_an_RPM_package&oldid=511236)

[Useful `fedpkg` commands](https://fedoraproject.org/wiki/Package_maintenance_guide#Common_fedpkg_commands)

`sources` files come from the [lookaside cache](https://fedoraproject.org/wiki/Package_Source_Control#Lookaside_Cache)

---


Download all sources in spec file:
```bash
spectool -g *spec
```

Make .src.rpm:
```bash
fedpkg srpm
```