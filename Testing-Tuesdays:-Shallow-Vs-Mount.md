# Testing with Enzyme's shallow() and mount()

The goal of writing tests is to be confident that the application works as expected. 

## Mount 

- Use for testing what's actually rendered


### Tests an actual text render output 

`mount()` working

```jsx
  describe('when tag title description from globalContent is NOT present', () => {
    beforeEach(() => {
      useFusionContext.mockImplementation(() => ({
        arcSite: 'no-site',
        globalContent: {
          Payload: [
            {
              organization: 'corecomponents',
              path: '/',
              slug: 'dogs',
              updated_on: '2019-12-02T16:54:49.632Z',
              name: 'Dogs',
            },
          ],
        },
      }));
    });

    it('should render a name', () => {
      const wrapper = mount(<TagTitle />);

      expect(wrapper.find('h1')).toHaveLength(1);
      expect(wrapper.text()).toBe('Dogs');
    });
  });
```

`shallow()` failing, not helping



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

# Resources 

- Kent C Dodds "Why I Never Use Shallow Rendering" https://kentcdodds.com/blog/why-i-never-use-shallow-rendering

