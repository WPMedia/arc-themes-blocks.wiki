# Testing with Enzyme's shallow() and mount()


## Mount 

- Use for testing what's actually rendered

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


