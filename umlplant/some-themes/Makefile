all:
	if [ ! -d rose ]; then \
		mkdir rose; \
	fi
	plantuml -tsvg -o rose/ *.puml
	for theme in amiga blueprint crt-amber mars mimeograph minty sunlust; do \
		if [ ! -d $$theme ]; then \
			mkdir $$theme; \
		fi; \
		plantuml -tsvg --theme $$theme -o $$theme/ *.puml; \
	done
clean:
	rm -rf rose amiga blueprint crt-amber mars mimeograph minty sunlust

