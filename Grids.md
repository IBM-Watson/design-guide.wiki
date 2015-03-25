# Grids

Grids enforce proportion and constraint upon our designs, providing order and structure to our information. The best grid is specific to the content being displayed and the design being used, as it is an extension of both. When used correctly [a grid will enhance, balance, and structure content](http://www.ibm.com/design/language/framework/visual/layout.shtml), so users can read and view the information with ease.

> Grids do not exist in a vacuum. They exist in relation to the content. We never start with a grid. We start with an idea which is then translated into a form, a structure.
>
> Linda van Deursen

When working with grids on the web, there are additional items that must be considered: the many and varied display sizes with variable content lengths, sizes, and types, numerous reading modes, and a wide potential range of additional user distractions. As such, one grid for all contexts is not a realistic expectation. Instead, grids need to be fluid and flexible, extending out from our content out.

> A ratio-based, modular approach to grids allows us to navigate a medium where we cannot know the container size, nor what type of content will flow into that container.
>
> [Nathan Ford](http://alistapart.com/article/content-out-layout)

Ratios can be used to help set the tone for compositions, choose one that makes sense for the type of content being displayed. Orderly, highly structured content or designs, like image galleries, may benefit from symmetric grids where each column is the same size. More organic content or designs, like a mixture of text and images, may benefit from asymmetric grids where column sizes are based on a harmonic ratio scale like the _golden ratio_; this can be especially powerful when the ratio is shared with our [typographic scale](/typography). Content or designs that are meant to be slightly chaotic may benefit from asymmetric grids where column sizes vary and are not directly tied to each other.

### Responsive Grids

When designing for the ever evolving unstable medium of the web, care needs to be taken in order to ensure that our layouts work no mater the context. In order to do so, our grids need to be flexible and fluid, stretching and condensing to fill their space. At some points, though, our design or our content will no longer be displayed the way we would like. At this point we should change our grid to allow our content and design to be rearranged into a more optimal display.

> Start with the small screen first, then expand until it looks like shit. TIME FOR A BREAKPOINT!
>
> [Stephen Hay](https://twitter.com/brad_frost/status/233263892191662081)

When designing responsive grids, the smallest size should be designed for first using as close to real content as possible. The point at which that grid breaks is based on our content and design, not based on device sizes, so determining at what point to change the grid will likely require working in the medium being designed for. In the Web, this likely will mean low fidelity wireframing in code and browser. Different combinations of types of content and content displays will likely require different breakpoints and different grids, sometimes as few as only requiring one grid for the whole range of displays, sometimes requiring multiple. The responsive layouts created for these content/design pairs can and should be reused even if the individual grids and breakpoints that make them up are not.