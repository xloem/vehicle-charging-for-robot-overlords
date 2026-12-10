%.hasm: %/assets/index.android.bundle
	hbc-disassembler "$<" "$@"
%.js: %/assets/index.android.bundle
	hbc-decompiler "$<" "$@"

%/AndroidManifest.xml %/assets/index.android.bundle: %.apk
	apktool d "$<" -o "$*"
%/base.apk: %.apkm
	mkdir -p "$*"
	unzip "$<" -d "$*"
