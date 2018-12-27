Welcome to the facilis wiki!

## Basic Usage

- First, create an activity with `BaseCardActivity()` as superClass and return your fragment container ViewGroup(generally an empty FrameLayout) in getFragmentContainer()
```
class MainActivity : BaseCardActivity() {

    //...

    override fun getFragmentContainer(): Int = R.id.fragmentContainer
}
```
- After that you can push fragments or popup using `pushFragment(BaseFragment)` or `pushPopup(BaseDialogFragment)` methods
  - [Creating a card fragment](https://github.com/premacck/facilis/wiki/Card-Fragment)
  - [Creating a popup with blur background](https://github.com/premacck/facilis/wiki/Popup-with-blur-background)
  - [Creating a fragment with a horizontal list of cards](https://github.com/premacck/facilis/wiki/Fragment-with-list-of-cards)
