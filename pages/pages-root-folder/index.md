---
#
# Use the widgets beneath and the content will be
# inserted automagically in the webpage. To make
# this work, you have to use › layout: frontpage
#
layout: frontpage
header:
  image_fullwidth: main_masthead.png
widget1:
  title: "Center for Living System Information"
  url: 'https://centerforlivingsystems.uchicago.edu/'
  image: CLS_logo.png
  text: 'National Science Foundation Physical Frontier Center at UChicago'
widget2:
  title: "Projects"
  url: '/projects/'
  text: 'Research projects and tools developed by the Center for Living Systems'
  image: AISoftware_resized.png
widget3:
  title: "Quantitative Imaging Tutorials"
  url: '/quantitative-imaging-tutorials/'
  image: imaging-tutorials.svg
  text: "Explore self-paced lessons on U-Net, cell segmentation and cell tracking."

permalink: /index.html


#
# Use the call for action to show a button on the frontpage
#
# To make internal links, just use a permalink like this
# url: /getting-started/
#
# To style the button in different colors, use no value
# to use the main color or success, alert or secondary.
# To change colors see sass/_01_settings_colors.scss
#
# callforaction:
#   url: https://tinyletter.com/feeling-responsive
#   text: Inform me about new updates and features ›
#   style: alert

#
# This is a nasty hack to make the navigation highlight
# this page as active in the topbar navigation
#
homepage: true
---

<!-- <div id="videoModal" class="reveal-modal large" data-reveal="">
  <div class="flex-video widescreen vimeo" style="display: block;">
    <iframe width="1280" height="720" src="https://www.youtube.com/embed/3b5zCFSmVvU" frameborder="0" allowfullscreen></iframe>
  </div>
  <a class="close-reveal-modal">&#215;</a>
</div> -->
