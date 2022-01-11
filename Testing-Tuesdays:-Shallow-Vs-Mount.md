# Testing with Enzyme's shallow() and mount()

The goal of writing tests is to be confident that the application works as expected. 

## Mount 

- Use for testing what's actually rendered

## Shallow 

- Use for testing what the composition is

## Examples

### Container has html but nested PrimaryFont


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

    // using mount
    const wrapper = mount(<Quote element={blockquote} className="my-custom-classname" />);
    expect(wrapper.find('blockquote').length).toBe(1);
    expect(wrapper.find('blockquote.my-custom-classname').length).toBe(1);
    expect(wrapper.find('blockquote').find('p').length).toBe(2);
    expect(wrapper.find('blockquote').find('span').length).toBe(1);
  });
```

`shallow()`
```jsx
    const wrapper = shallow(<Quote element={blockquote} className="my-custom-classname" />);
    expect(wrapper.find('SecondaryFont').length).toBe(2);
    expect(wrapper.find('PrimaryFont.citation-text').length).toBe(1);
```

```jsx
  // blocks/article-body-block/chains/article-body/_children/quote.jsx
import React from 'react';

import { PrimaryFont, SecondaryFont } from '@wpmedia/shared-styles';
import List from './list';

export default ({ element, className }) => {
  const { content_elements: contentElements = [], citation = {}, _id: elementId } = element;

  // Only allow text and list contentElement types
  const quoteItems = [];
  contentElements.forEach((contentItem) => {
    if (contentItem.type === 'text'
      && Object.prototype.hasOwnProperty.call(contentItem, 'content')) {
      quoteItems.push(<SecondaryFont
        as="p"
        key={contentItem._id}
        dangerouslySetInnerHTML={{ __html: contentItem.content }}
      />);
    }
    if (contentItem.type === 'list') {
      const { list_type: listType, items: listItems } = contentItem;
      quoteItems.push(<List
        key={contentItem._id}
        listType={listType}
        listItems={listItems}
      />);
    }
  });
  if (citation.type === 'text' && citation.content !== null && citation.content !== undefined && citation.content !== '') {
    quoteItems.push(
      // doesn't look like it has id
      // via https://github.com/washingtonpost/ans-schema/search?p=2&q=citation&unscoped_q=citation
      <PrimaryFont as="span" key={citation.content} className="citation-text">
        &mdash;
        &nbsp;
        {citation.content}
      </PrimaryFont>,
    );
  }

  return (
    <blockquote
      key={elementId}
      className={className}
      cite={element.citation && element.citation.content}
    >
      {quoteItems}
    </blockquote>
  );
};

```

`shallow()`
```
    <blockquote className="my-custom-classname" cite="Lorem Ipsum Generator">
      <SecondaryFont as="p" dangerouslySetInnerHTML={{...}} />
      <SecondaryFont as="p" dangerouslySetInnerHTML={{...}} />
      <List listType="ordered" listItems={{...}} />
      <PrimaryFont as="span" className="citation-text">
        —  
        Lorem Ipsum Generator
      </PrimaryFont>
    </blockquote>
```

`mount()`
```
   <_default element={{...}} className="my-custom-classname">
      <blockquote className="my-custom-classname" cite="Lorem Ipsum Generator">
        <SecondaryFont as="p" dangerouslySetInnerHTML={{...}}>
          <p as="p" dangerouslySetInnerHTML={{...}} />
        </SecondaryFont>
        <SecondaryFont as="p" dangerouslySetInnerHTML={{...}}>
          <p as="p" dangerouslySetInnerHTML={{...}} />
        </SecondaryFont>
        <List listType="ordered" listItems={{...}}>
          <styled.ol primaryColor={[undefined]}>
            <StyledComponent primaryColor={[undefined]} forwardedComponent={{...}} forwardedRef={{...}}>
              <ol className="sc-bwzfXH KwFIG">
                <styled.li dangerouslySetInnerHTML={{...}} primaryColor={[undefined]}>
                  <StyledComponent dangerouslySetInnerHTML={{...}} primaryColor={[undefined]} forwardedComponent={{...}} forwardedRef={{...}}>
                    <li dangerouslySetInnerHTML={{...}} className="sc-bdVaJa cQBuoz" />
                  </StyledComponent>
                </styled.li>
                <styled.li dangerouslySetInnerHTML={{...}} primaryColor={[undefined]}>
                  <StyledComponent dangerouslySetInnerHTML={{...}} primaryColor={[undefined]} forwardedComponent={{...}} forwardedRef={{...}}>
                    <li dangerouslySetInnerHTML={{...}} className="sc-bdVaJa cQBuoz" />
                  </StyledComponent>
                </styled.li>
              </ol>
            </StyledComponent>
          </styled.ol>
        </List>
        <PrimaryFont as="span" className="citation-text">
          <span as="span" className="citation-text">
            —  
            Lorem Ipsum Generator
          </span>
        </PrimaryFont>
      </blockquote>
    </_default>

```

## Testing props implmentation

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

# Warning 

"With shallow rendering, I can refactor my component's implementation and my tests break. With shallow rendering, I can break my application and my tests say everything's still working."

# Resources 

- Kent C Dodds "Why I Never Use Shallow Rendering" https://kentcdodds.com/blog/why-i-never-use-shallow-rendering
- `shallow()` https://enzymejs.github.io/enzyme/docs/api/shallow.html
- `mount()` https://enzymejs.github.io/enzyme/docs/api/ReactWrapper/mount.html

