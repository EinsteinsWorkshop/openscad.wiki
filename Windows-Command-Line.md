
## Test Cases for command line parsing

Commandline          | arg1      | arg2  | arg3
---------------------|-----------|-------|-----
"abc" d e            | abc       | d     | e
a\\\\\\b d"e f"g h   | a\\\\\\b  | de fg | h
a\\\\\\"b c d        | a\\"b     | c     | d
a\\\\\\\\"b c" d e   | a\\\\b c  | d     | e

### Sources:
* [http://msdn.microsoft.com/en-us/library/17w5ykft%28v=vs.85%29.aspx]
* [http://blogs.msdn.com/b/twistylittlepassagesallalike/archive/2011/04/23/everyone-quotes-arguments-the-wrong-way.aspx]
