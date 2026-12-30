# Sign in to FormCargo

This plugin adds the FormCargo connector. If its tools are missing or ask to
sign in, guide the person to connect FormCargo in Claude. A FormCargo page
opens where they sign in or sign up (free, no card), pick a workspace and
choose **Allow full access** (or turn some permissions off). Never ask for a
password, code or token in chat. Once the tools appear, call `list_forms` to
confirm.
