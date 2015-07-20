```java


import com.asynhkm.productchecker.Util.Tool;
import com.hkm.advancedtoolbar.iOS.SearchCustomActionBar;
import com.hkm.editorial.data.manager.Search;
import com.hkm.editorial.data.manager.asyclient;
import com.hkm.editorial.fragment.noresult;
import com.hkm.editorial.fragment.searchlist;

import de.madcyph3r.materialnavigationdrawer.MaterialNavigationDrawer;

/**
 * Created by hesk on 15/5/15.
 */
public class actionSupportiOSver<MaterdrawerActivity extends MaterialNavigationDrawer> implements SearchCustomActionBar.OnSearchListener {
    /**
     * search engine start part
     */
    private SearchCustomActionBar searchView;
    private MaterdrawerActivity mmainActivity;
    private String TAG = "search_tag";

    public actionSupportiOSver(MaterdrawerActivity mainActivity) {
        mmainActivity = mainActivity;
    }

    /**
     * This method is called every time the EditText change it content
     *
     * @param searchview the searchview  iOSSearchActionBar
     * @param constraint the current input data
     */
    @Override
    public void onQuickSearch(SearchCustomActionBar searchview, CharSequence constraint) {

    }

    /**
     * This method is called when the user press the search button on the keyboard
     *
     * @param searchview the searchview iOSSearchActionBar
     * @param constraint the current input data
     */
    @Override
    public void onSearchHint(SearchCustomActionBar searchview, CharSequence constraint) {

    }

    /**
     * This method is called when the click is pressed
     */
    @Override
    public void onClose() {

    }

    /**
     * This is called when the search button is clicked
     *
     * @param searchview the searchview iOSSearchActionBar
     * @param query      the string in chars of the search query
     */
    @Override
    public void onSearchClick(SearchCustomActionBar searchview, CharSequence query) {
        if (query.toString().equalsIgnoreCase("")) {
            Tool.trace(mmainActivity, "please enter your query for the search");
        } else {
            final searchlist result = searchlist.newInstance(query);

            final Search search = new Search(query, 1, mmainActivity, new asyclient.callback() {
                @Override
                public void onSuccess(String data) {
                    result.update();
                }

                @Override
                public void onFailure(String message, int code, boolean systematic) {
                    mmainActivity.changeFragment(new noresult(), "no result");
                }

                @Override
                public void beforeStart(asyclient task) {
                    mmainActivity.changeFragment(result, "search result");
                }
            });
        }
    }
}

```