To create a fragment containing a horizontal list of cards:
- Create a container fragment (to contain the child card fragments in the `ViewPager`) with `BaseCardListContainerFragment() as the superclass:
```
class ListOfCardsContainerFragment : BaseCardListContainerFragment() {

    override fun onCreateView(inflater: LayoutInflater, container: ViewGroup?, savedInstanceState: Bundle?): View? =
            inflater.inflate(R.layout.fragment_list_of_cards_container, container, false)

    /**
     * Return the number of items to be inflated in the [viewPager]
     */
    override fun baseCardCount(): Int = 10

    /**
     * Return the background layout (preferably BlurLayout) for effects during transition, return null for transparent background and no effects
     */
    override fun backgroundBlurLayout(): ViewGroup? = blurLayout

    /**
     * Return the [ViewPager] which will contain the [BaseCardFragment]s
     */
    override fun viewPager(): ViewPager = cardViewPager

    /**
     * Put here what you'd put in the [getItem(position: Int)] method of the [ViewPager]
     */
    override fun baseCardToInflate(position: Int): BaseCardFragment = ListOfCardsChildFragment.newInstance(getRandomImageUrl())
}
```
  - Sample XML of the container fragment (refer to styles.xml for style templates):
```
<?xml version="1.0" encoding="utf-8"?>
<RelativeLayout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    style="@style/MatchParentMatchParent">

    <io.alterac.blurkit.BlurLayout
        android:id="@+id/blurLayout"
        style="@style/BlurLayoutFullScreen" />

    <com.prembros.facilis.swiper.DeckViewPager
        android:id="@+id/cardViewPager"
        style="@style/MatchParentMatchParent"
        app:min_alpha="0.4"
        app:padding_percentage="10" />

</RelativeLayout>
```