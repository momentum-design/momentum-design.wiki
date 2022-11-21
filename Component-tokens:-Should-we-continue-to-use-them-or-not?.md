In Nov1, 2022, the team started the discussion on whether to keep using component tokens or not.

Here is the analysis of the decision to be made
[Component Token Analysis.pdf](https://github.com/momentum-design/momentum-design/files/9920486/Component.Token.Analysis.pdf)

#### Discussion on Nov 9th

Requirements to Component tokens:

- Should allow customising every styling aspect of a component
  - Doesn't matter what route we choose with components, component tokens will be a vital part of a radix-ui like component lib
- Should ideally be lazy loaded
  - Example: If a consumer only uses 1 component of Momentum, ideally only the related component tokens will be loaded
- Is css variables the right approach?
  - Yes, we could take the same approach as material-web component library does it.
  - If consumers want to customize, they would need to use our token builder to modify the tokens and export the css and import that css (either one global css file or specific component css files).