
%/AndroidManifest.xml: %.apk
	apktool d "$<" -o "$*"

%/base.apk: %.apkm
	mkdir -p "$*"
	unzip "$<" -d "$*"
