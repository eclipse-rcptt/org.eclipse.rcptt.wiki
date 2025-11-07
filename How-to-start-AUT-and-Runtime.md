RCPTT uses AJDT to instrument AUT. It requires preconfiguration. Runtime tests and AUTs will not work without it.

JVM should be started with following argument or equivalent:
```
-Dosgi.framework.extensions=org.eclipse.equinox.weaving.hook
```
Plugin `org.eclipse.equinox.weaving.aspectj` should be autostarted.