{{- $base := strings.TrimSuffix "/" site.BaseURL -}}
# {{ .Title }}

> {{ .Description }}

- Question: {{ .Params.question }}
- Topic: {{ .Parent.Title }}
- Author: {{ site.Params.author | default "Jamal Hansen" }}
- Full post: {{ .Params.source_post | absURL }}
- This page: {{ .Permalink }}

{{ replace .RawContent "](/" (printf "](%s/" $base) }}
