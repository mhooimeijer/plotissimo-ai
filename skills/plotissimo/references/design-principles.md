<!-- From https://www.plotissimo.com/docs/design_principles.html (Design principles) -->

# Plotissimo – design principles

This page sets out the principles Plotissimo is built on, and what you can rely on when you use it.

## Simple to use

- **Plain JavaScript, no dependencies.** You load one script and one stylesheet, or import an ES module from npm. It
  works with any framework, or with none.
- **Your data and options, nothing else.** Plotissimo knows nothing about your application. Links, dialogs and actions
  are your own functions, and the chart calls them from its events and popups.
- **Sensible defaults.** A chart needs only its data. Every option has a default that suits most cases, and any option
  you set overrides its default.
- **What you write is what you see.** An option shows up where it says it will. A title you set on the bottom axis is
  on the bottom axis, whatever the orientation or direction of the chart. Nothing you configured is hidden or moved
  unless you ask for it.

## Styled with CSS

- **Colours, fonts and lines come from the stylesheet,** not from the code. Themes such as light, dark, minimal or
  your own are written in CSS, and every part of a chart has a fixed class name you can style.
- **Sharp at any size.** Charts are SVG. They fill their container and resize with it.

## Accessible and safe

- **For everyone.** Every chart gets a description for screen readers, written from its data, and can add its data as
  tables.
  Everything you can click can also be reached with the keyboard. A colour-blind-safe palette is built in, and
  charts do not animate when the visitor's system asks for less motion.
- **Your data is never run as code.** Names and labels from your data are never treated as code or markup.
- **Private.** The library does not contact any server. The licence key is checked in the browser, and nothing about
  your site, your users or your data is sent anywhere.

## Reliable

- **A stable API.** **When you upgrade within 1.x, your code keeps working.** Everything the [user guide](https://www.plotissimo.com/docs/guide.html)
  describes, such as chart types, options, events and methods, stays as it is until version 2.0. New versions may add
  features and fix bugs, but they don't remove or rename anything you use.
- **Tested.** Every release is checked by unit tests, by type-checking the example code against the type definitions,
  and by comparing screenshots of every example page.
