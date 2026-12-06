# {{ .Title | default "Blog" }}

{{ range .Paginator.Pages -}}
- [{{ .Title }}]({{ with .OutputFormats.Get "markdown" }}{{ .Permalink }}{{ end }}) ({{ .Date.Format "2 Jan 2006" }}): {{ .Description | default (.Summary | plainify) | truncate 100 }}
{{ end -}}
{{ if gt .Paginator.TotalPages 1 }}
{{ with .Paginator.Prev }}[← Previous]({{ .URL | absURL }}) {{ end }}Page {{ .Paginator.PageNumber }} of {{ .Paginator.TotalPages }}{{ with .Paginator.Next }} [Next →]({{ .URL | absURL }}){{ end }}
{{ end -}}
