# miro

   View markdown on console using ANSI escape code

## install


   ```
   cpan install Text::VisualWidth::PP
   ```

   Copy **miro** to directory thought path.

   If you need code syntax high light, Install source-highlight.
   like this.

   ```
   # apt install source-highlight
   ```

   If you need sixel or iTrem2 image protocol

   ```
   # apt install libsixel-bin
   # apt install imgcat
   ```

## usage

   ```
   $ miro <markdown file>
   ```

   using with less

   ```
   $ miro -l <markdown file> | less -R
   ```

## options

 * -l, -less: for less mode( like `miro -l | less` )
 * -p, -present: presentation mode(page by H1,H2)
 * -s, -slide: slide mode (for marp and so on)(page by  <HR>)
 * -g, -graphic_sixel: use graphic to sixel
 * -i, -iterm2: use graphic to itram2

## samples

   ![test1](https://github.com/tksmiura/miro/blob/master/test/test_screenshot1.png)
   ![test2](https://github.com/tksmiura/miro/blob/master/test/test_screenshot2.png)
