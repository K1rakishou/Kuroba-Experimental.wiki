## There is a set of user-created themes, you can find them [here](https://github.com/K1rakishou/Kuroba-Experimental/issues/203)

The app has only two themes: Light and Dark. 

You can switch between them manually (by clicking the sun/moon icon in the drawer) or you can just leave it to your system (only works on Android Q and above and is disabled by default. To enable it back go to Settings -> Theme -> Click three dot menu -> Uncheck "Ignore system Day/Night mode").

If you want to create your own theme, the easiest way to do it is:

- Go to settings -> Appearance -> Theme.
- Export the default theme (light or dark).
- Change colors/theme name/etc.
- Import it back. (As of v0.5.X you can import it directly from clipboard, meaning you can copy the theme json and then click "Import from clipboard" in themes settings screen).

You can also use this example to start creating your own theme (it's the default dark theme).

```
{
  "name": "Kuroneko",
  "is_light_theme": false,
  "light_nav_bar": true,
  "light_status_bar": true,
  "accent_color": "#ffe0224e",
  "primary_color": "#ff090909",
  "back_color": "#ff171616",
  "post_details_color": "#ff7b7b85",
  "post_highlight_quote_color": "#ff612c38",
  "post_highlighted_color": "#60947383",
  "post_inline_quote_color": "#ff794e94",
  "post_link_color": "#ffab4d7e",
  "post_name_color": "#ff996878",
  "post_quote_color": "#ffab4d63",
  "post_saved_reply_color": "#6078616c",
  "post_spoiler_color": "#ff000000",
  "post_spoiler_reveal_text_color": "#ffffffff",
  "post_subject_color": "#ffd5a6bd",
  "post_unseen_label_color": "#ffbf3232",
  "text_color_hint": "#ff7b7b85",
  "text_color_primary": "#ffaeaed6",
  "text_color_secondary": "#ff8c8ca1",
  "bookmark_counter_has_replies_color": "#ffff4444",
  "bookmark_counter_normal_color": "#ff33b5e5",
  "bookmark_counter_not_watching_color": "#ff898989",
  "divider_color": "#1effffff",
  "error_color": "#ffff4444"
}
```

Theme colors are represented as a hexadecimal ARGB values starting with "#" symbol (It can be omitted as well as the alpha which will be defaulted to 0xff).
Basically for color "#ff123abc" valid forms are: "#123abc", "123abc", "123ABC".

#### Colors guide is here:

https://github.com/K1rakishou/Kuroba-Experimental/blob/develop/docs/themes/new_theme_colors_1.png

https://github.com/K1rakishou/Kuroba-Experimental/blob/develop/docs/themes/new_theme_colors_2.png

https://github.com/K1rakishou/Kuroba-Experimental/blob/develop/docs/themes/new_theme_colors_3.png

https://github.com/K1rakishou/Kuroba-Experimental/blob/develop/docs/themes/new_theme_colors_4.png

https://github.com/K1rakishou/Kuroba-Experimental/blob/develop/docs/themes/new_theme_colors_5.png