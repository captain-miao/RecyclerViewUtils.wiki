Welcome to the RecyclerViewUtils wiki!
# refresh and load more recycler view

## Gradle
```
repositories {
    maven { url "https://oss.sonatype.org/content/repositories/snapshots" }
}

dependencies {
    compile compile 'com.github.captain-miao:recyclerviewutils:1.1.8-SNAPSHOT'
}
```
## layout
```
<?xml version="1.0" encoding="utf-8"?>
<RelativeLayout xmlns:android="http://schemas.android.com/apk/res/android"
                android:layout_width="match_parent"
                android:layout_height="match_parent"
                android:background="@color/light_grey">

    <com.github.captain_miao.recyclerviewutils.WrapperRecyclerView
        android:id="@+id/recycler_view"
        android:layout_width="match_parent"
        android:layout_height="match_parent">

    </com.github.captain_miao.recyclerviewutils.WrapperRecyclerView>
</RelativeLayout>
```
## BaseWrapperRecyclerAdapter
    //Content itemViewHolder replace onCreateViewHolder()
    public abstract VH onCreateItemViewHolder(ViewGroup parent, int viewType);
    //Content itemViewHolder replace onBindViewHolder()
    public abstract void onBindItemViewHolder(final VH holder, int position);
```
public class SimpleAdapter extends BaseWrapperRecyclerAdapter<String, SimpleAdapter.ItemViewHolder> {

    @Override
    public ItemViewHolder onCreateItemViewHolder(ViewGroup parent, int viewType) {
        View view = LayoutInflater.from(parent.getContext())
                .inflate(R.layout.list_item, parent, false);

        return new SimpleAdapter.ItemViewHolder(view);
    }


    @Override
    public void onBindItemViewHolder(SimpleAdapter.ItemViewHolder vh, int position) {
        vh.mTvContent.setText(getItem(position));
    }


    public class ItemViewHolder extends ClickableViewHolder{
        public TextView mTvContent;

        public ItemViewHolder(View view) {
            super(view);
            mTvContent = (TextView) view.findViewById(R.id.tv_content);
        }
    }

}

```

## LinearLayout recycler view
```
    private SimpleAdapter mAdapter;
    private WrapperRecyclerView mWrapperRecyclerView;
    @Override
    protected void onCreate(Bundle savedInstanceState) {
        ...
        setContentView(R.layout.ac_refresh_recycler_view);
        ...

        mWrapperRecyclerView = (WrapperRecyclerView) findViewById(R.id.recycler_view);
        final LinearLayoutManager linearLayoutManager = new LinearLayoutManager(this);
        mWrapperRecyclerView.setLayoutManager(linearLayoutManager);
        mAdapter = new SimpleAdapter(new ArrayList<String>());
        mAdapter.setLoadMoreFooterView(new DefaultLoadMoreFooterView(this));
        mWrapperRecyclerView.setAdapter(mAdapter);

        mWrapperRecyclerView.setRecyclerViewListener(new RefreshRecyclerViewListener() {
            @Override
            public void onRefresh() {

            }

            @Override
            public void onLoadMore(int pagination, int pageSize) {

            }
        });
        mWrapperRecyclerView.post(new Runnable() {
            @Override
            public void run() {
                mWrapperRecyclerView.autoRefresh();
            }
        });
    }
```