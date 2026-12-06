# {{ .Site.Title }}

> {{ .Site.Params.description }}

Author: {{ .Site.Params.author }}
{{ range slice "tech" "products" "biz" "misc" }}
{{- with site.GetPage (printf "/%s" .) }}
## {{ .Title }}

{{ range .RegularPages.ByDate.Reverse -}}
- [{{ .Title }}]({{ with .OutputFormats.Get "markdown" }}{{ .Permalink }}{{ end }}): {{ .Date.Format "2006-01-02" }}
{{ end -}}
{{ end -}}
{{ end -}}
