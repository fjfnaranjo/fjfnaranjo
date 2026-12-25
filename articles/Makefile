.DELETE_ON_ERROR:

PODMAN_CMD_BASE=podman run --rm --volume ".:/host" -w /host
PODMAN_PANDOC=$(PODMAN_CMD_BASE) pandoc/minimal

ARTICLE_SOURCES := $(wildcard content/*/index.md)
ARTICLES := $(patsubst content/%/index.md,content/%/index.html,$(ARTICLE_SOURCES))

.PHONY: all
all: $(ARTICLES)

.PHONY: clean
clean:
	@$(RM) $(ARTICLES)

content/%/index.html: content/%/index.md article.tpl.html
	@$(PODMAN_PANDOC) "$<" \
		--from=markdown+smart \
		--to=html5 \
		--standalone \
		--template=article.tpl.html \
		--syntax-highlighting=pygments \
		--resource-path="$(<D)" \
		--output="$@"
