Template matchers are the most important part of the template as nuclei print results based on what we define in the matchers block of the template. Generally, weak matchers results into templates producing false-positive results and in some cases false negatives.

To write a nuclei template with unique matchers, we need to keep in mind that the matcher should not only detect the specific vulnerable response but also discard any random web server producing a similar response, for that we need to consider two criteria as listed below.

1) **Number** of matchers to use
2) **Type** of matchers to use

**Minimum 2** matchers are sufficient to write nuclei templates. Using different types of matchers always helps to write unique matcher, i.e HTTP **status code**, **content-type**.

| Matchers DO's              | Matchers DOn'ts                  |
| -------------------------- | ---------------------------------|
| ✅ Using matchers condition | ❌ Using single matcher          |
| ✅ Using multiple matchers  | ❌ Using only status matcher     |
| ✅ Using request condition  | ❌ Using input data as a matcher |

**Nuclei results are as good as its matchers**, here is an example of an ideal matcher block:-

```yaml
   # Example matcher block
    matchers-condition: and
    matchers:

        # Status Code
      - type: status
        status:
          - 200

        # Content Type
      - type: word
        words:
          - "application/json"
        part: header

        # Response String
      - type: word
        words:
          - "Unique string from response body"
        part: body
```
