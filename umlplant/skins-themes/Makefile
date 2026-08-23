SRC      := themes.puml
OUTDIR   := svg
THEMEDIR := $(OUTDIR)/themes
SKINDIR  := $(OUTDIR)/skins
BUILDDIR := build
PLANTUML := plantuml

THEMES := _none_ amiga aws-orange black-knight bluegray blueprint \
          carbon-gray cerulean cloudscape-design crt-amber cyborg \
          hacker mars materia metal mimeograph minty mono plain \
          reddress-darkblue reddress-lightblue sandstone silver \
          sketchy spacelab sunlust superhero toy united vibrant

SKINS := debug plantuml rose

THEME_SVGS := $(addprefix $(THEMEDIR)/,$(addsuffix .svg,$(THEMES)))
SKIN_SVGS  := $(addprefix $(SKINDIR)/,$(addsuffix .svg,$(SKINS)))

.PHONY: all themes skins clean list

all: themes skins

themes: $(THEME_SVGS)
skins:  $(SKIN_SVGS)

# --- Themes -----------------------------------------------------------
# Swap whichever "!theme X" line is currently active (uncommented) for
# "!theme <stem>". PlantUML names its output after the input file, so
# the .svg lands in $(THEMEDIR) with the theme name.
$(THEMEDIR)/%.svg: $(SRC) | $(THEMEDIR) $(BUILDDIR)
	sed -E 's/^!theme .*/!theme $*/' $(SRC) > $(BUILDDIR)/theme-$*.puml
	$(PLANTUML) -tsvg -o $(abspath $(THEMEDIR)) $(BUILDDIR)/theme-$*.puml
	mv $(THEMEDIR)/theme-$*.svg $(THEMEDIR)/$*.svg

# --- Skins --------------------------------------------------------------
# Comment out the active theme line (skins are the legacy styling
# mechanism and shouldn't be fighting an active theme), then uncomment
# the one "'skin <stem>" line that matches this skin.
$(SKINDIR)/%.svg: $(SRC) | $(SKINDIR) $(BUILDDIR)
	sed -E -e "s/^!theme /'!theme /" -e "s/^'skin $*$$/skin $*/" $(SRC) > $(BUILDDIR)/skin-$*.puml
	$(PLANTUML) -tsvg -o $(abspath $(SKINDIR)) $(BUILDDIR)/skin-$*.puml
	mv $(SKINDIR)/skin-$*.svg $(SKINDIR)/$*.svg

$(THEMEDIR) $(SKINDIR) $(BUILDDIR):
	mkdir -p $@

list:
	@echo "Themes:"; echo $(THEMES) | tr ' ' '\n'
	@echo "Skins:"; echo $(SKINS) | tr ' ' '\n'

clean:
	rm -rf $(OUTDIR) $(BUILDDIR)
