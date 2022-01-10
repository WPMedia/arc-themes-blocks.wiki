# Testing with Enzyme's shallow() and mount()

The goal of writing tests is to be confident that the application works as expected. 

## Mount 

- Use for testing what's actually rendered


### Tests an actual text render output 

`mount()` working as expected

```jsx
 // blocks/article-body-block/chains/article-body/_children/quote.test.jsx
it('should render a quote when it is provided with the necessary data', () => {
    const blockquote = {
      _id: 'CYYF74NCBRF23I41Y6232MKQZILWKA',
      type: 'quote',
      content_elements: [{
        type: 'text',
        content: 'A block quote is for when you’re citing another text at length. It’s important that it’s formatted differently so that readers know you’re quoting from another source. Block quotes an have multiple paragraphs – this one has 4 total.',
        additional_properties: {
          comments: [],
          inline_comments: [],
        },
        _id: 'F6UMSFZWKNANBHQ2V5A12344CRSRGI',
      }, {
        type: 'text',
        content: 'Lorem ipsum dolor sit amet, consectetur adipiscing elit. Nunc nulla ligula, lobortis egestas urna vel, pulvinar dapibus nunc. Nulla rutrum, ligula ac rutrum tempor, erat lectus posuere ipsum, quis facilisis velit neque quis erat.',
        additional_properties: {
          comments: [],
          inline_comments: [],
        },
        _id: 'ULIZJUZ3PZCH3HKO42K412ZUZMASDU',
      }, {
        type: 'list',
        list_type: 'ordered',
        items: [
          {
            type: 'text',
            content: 'Indented under 2',
            _id: 'OWQEXQT6N5BTPF2CDZYVND6IAQ',
          },
          {
            type: 'text',
            content: 'Another thing indented under 2',
            _id: 'UG52XTXHHRDN5KUPKCGTKE4NMM',
          },
        ],
        _id: 'FLXZDZLOFRGNLMALFGLJGLDPAM',
      }],
      subtype: 'blockquote',
      citation: {
        type: 'text',
        content: 'Lorem Ipsum Generator',
      },
    };

    const { default: Quote } = require('./quote');
    const wrapper = shallow(<Quote element={blockquote} className="my-custom-classname" />);
    expect(wrapper.find('blockquote.my-custom-classname').length).toBe(1);
    expect(wrapper.find('blockquote').find('p').length).toBe(2);
    expect(wrapper.find('blockquote').find('span').length).toBe(1);
  });
```

```
  // blocks/article-body-block/chains/article-body/_children/quote.jsx
  return (
    <blockquote
      key={elementId}
      className={className}
      cite={element.citation && element.citation.content}
    >
      {quoteItems}
    </blockquote>
  );
```

`shallow()` failing, does not help understanding 



## Shallow 

- Can be used to test props passed to a nested components. (In some cases, testing what's rendered may be better. Yet testing accessibility can be tricky.)


via https://github.com/WPMedia/arc-themes-blocks/blob/canary/blocks/header-nav-chain-block/chains/header-nav-chain-block/_children/horizontal-links/default.test.jsx#L181
```jsx
  it('should render the block with the default aria-label', () => {
    jest.mock('fusion:content', () => ({
      useContent: jest.fn(() => ({
        children: [],
      })),
    }));
    const { default: LinksBar } = require('./default');
    const wrapper = shallow(<LinksBar />);

    expect(wrapper.find('.horizontal-links-bar').props()).toHaveProperty(
      'aria-label',
      'Top Links',
    );
  });
```

https://github.com/WPMedia/arc-themes-blocks/blob/canary/blocks/header-nav-chain-block/chains/header-nav-chain-block/_children/horizontal-links/default.jsx
```jsx
    <ReadableTextNavigationBar
      key={id}
      color={readableContrastingColor}
      className="horizontal-links-bar"
      aria-label={ariaLabel || phrases.t('header-nav-chain-block.links-element-aria-label')}
    >
```

# Resources 

- Kent C Dodds "Why I Never Use Shallow Rendering" https://kentcdodds.com/blog/why-i-never-use-shallow-rendering

