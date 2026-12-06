# {{ .Site.Title }}
{{ with where .Site.RegularPages "Section" "products" }}
## Products

{{ range . -}}
- [{{ .Title }}]({{ with .OutputFormats.Get "markdown" }}{{ .Permalink }}{{ end }}): {{ .Params.description }}
{{ end -}}
{{ end }}
## Latest Posts

{{ range first 5 (where .Site.RegularPages "Section" "tech").ByDate.Reverse -}}
- [{{ .Title }}]({{ with .OutputFormats.Get "markdown" }}{{ .Permalink }}{{ end }}) ({{ .Date.Format "2006/01/02" }}): {{ .Description | default (.Summary | plainify) | truncate 100 }}
{{ end }}
{{ with .Site.GetPage "/tech" }}[View All Posts]({{ with .OutputFormats.Get "markdown" }}{{ .Permalink }}{{ end }}){{ end }}

---
{{ range slice "tech" "biz" "misc" }}
{{- with site.GetPage (printf "/%s" .) }}
- [{{ .Title | title }}]({{ with .OutputFormats.Get "markdown" }}{{ .Permalink }}{{ end }})
{{- end }}
{{- end }}
