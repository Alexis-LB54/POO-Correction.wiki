Welcome to the POO-Correction wiki!
// Place your key bindings in this file to override the defaults
[
    {
        "key": "alt+d",
        "command": "type",
        "when": "editorTextFocus && editorLangId == php",
        "args": {
            "text": "var_dump($foo);\ndie();"
        }
    }
]