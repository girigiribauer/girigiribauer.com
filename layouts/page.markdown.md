# {{ .Title }}

- URL: {{ .Permalink }}
- Date: {{ .Date.Format "2006-01-02" }}
- Author: {{ .Site.Params.author }}
{{- with .Params.tags }}
- Tags: {{ delimit . ", " }}
{{- end }}

{{ .RawContent }}
