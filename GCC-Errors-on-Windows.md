Not directly related to hlc-compiler, but here some info.


## `WinMain` errors

Sometimes you might face `undefined reference to 'WinMain'` errors when you run `gcc` command.

This might be resolved by editing `hlc_main.c`, for example inserting the below:

```C
#ifndef _CONSOLE
int WINAPI WinMain(HINSTANCE hInstance, HINSTANCE hPrevInstance, LPSTR lpCmdLine, int nCmdShow) {
	#ifdef HL_WIN_DESKTOP
	return wmain(__argc, __argv);
	#else
	return main(__argc, __argv);
	#endif
}
#endif
```

cf. https://community.heaps.io/t/how-to-compile-c-files-generated-by-hashlink/74/12


## [DbgHelp function](https://docs.microsoft.com/ja-jp/windows/win32/debug/dbghelp-functions) errors

Sometimes you might face errors like below when you run `gcc` command.

```
undefined reference to `__imp_SymSetOptions'
undefined reference to `__imp_SymInitialize'
undefined reference to `__imp_SymFromAddrW'
undefined reference to `__imp_SymGetLineFromAddrW64'
```

These might be resolved by linking (i.e. adding to `--exFiles` option of hlc-compiler) `dbghelp.dll` or `dbghelp.lib`.