{{- /* A post as plain Markdown: a short header, then the post's own source with site links made
       absolute and shortcodes (the signup form) removed. Used by the per-post copy and llms-full.txt. */ -}}
{{- $base := strings.TrimSuffix "/" site.BaseURL -}}
{{- $series := "" -}}
{{- with .Params.series }}{{ if reflect.IsSlice . }}{{ $series = index . 0 | string }}{{ else }}{{ $series = . | string }}{{ end }}{{ end -}}
# {{ .Title }}
{{ with .Description }}
> {{ . }}
{{ end }}
- Author: {{ site.Params.author }}
- Published: {{ .Date.Format "2006-01-02" }}
{{- if ne (.Lastmod.Format "2006-01-02") (.Date.Format "2006-01-02") }}
- Updated: {{ .Lastmod.Format "2006-01-02" }}
{{- end }}
{{- with $series }}
- Series: {{ . }}
{{- end }}
- Web page: {{ .Permalink }}

{{ $body := .RawContent | replaceRE `\{\{[<%][^}]*[>%]\}\}\n?` "" -}}
{{- $body = replace $body "](/" (printf "](%s/" $base) -}}
{{- /* Images and files that sit beside the post: point them at the post's own address. */ -}}
{{- $body = replaceRE `\]\(((?:[^)/:#\s]+/)*[^)/:#\s]+\.(?:png|jpe?g|gif|webp|svg|pdf|csv|sql|py))` (printf "](%s$1" .Permalink) $body -}}
{{ $body | strings.TrimSpace }}
