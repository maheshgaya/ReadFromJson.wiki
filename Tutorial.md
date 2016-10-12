# Tutorial
## Description
This tutorial will show you how to read a JSON file in an Android app. It will use a background thread ([AsyncTask](https://developer.android.com/reference/android/os/AsyncTask.html)) to read from a `.json` file using an [Input Stream](https://developer.android.com/reference/java/io/InputStream.html) and a [JsonObject](https://developer.android.com/reference/org/json/JSONObject.html) to get the [JSON](http://www.json.org/) data.

### Why use AsyncTask?
The reason is that you want your app to be smooth. Getting a large JSON file can slow down your app if you do that on the main thread. Usually, the main thread is used to process the views of your app, and you don't work your user to wait for a long time before the get a response of their touch or tap action.

### Why use Activity and Fragment?
The idea behind using activities and fragments is so that you can make responsive layout (this is beyond the scope of this tutorial). Making a responsive layout means that you want to preserve a certain layout across a phone, tablet or other mobile devices while also improving the user experience. A layout for a phone will be different for a tablet as the screen is larger in a tablet, and even the phone screens vary now. So, you want to make sure that you provide a good user experience to your user. You can learn more about the design philosophy [here](https://developer.android.com/guide/components/fragments.html#Design)

If you use fragments and activities, you will save you a lot of coding time as you don't have to rewrite the same code over and over again. Basically, you put your content into the fragments and your menus and navigations into the activities. Then, when you are design other interfaces, you just need to create new layout files and adjust your code a little bit.

## Contents of this tutorial
1. Create a .json file in the assets folder
2. Define a constant class
3. Define a model class
4. Create a custom adapter
5. Add the xml files
6. Create the activity class
7. Create the fragment class

### Let's get Started
1. Add the `.json` file into your `Assets Folder`

  Create the folder
  
  ```
  File -> New -> Folder -> Assets Folder
  ```
  
  Add a `.json` file to the folder. *You can read more about JSON [here](http://www.json.org/)*
  
  ```
  a. Right click on the assets folder in your project tree
  b. New -> File
  c. Give the file a name with the extension '.json'
  d. You can add your own JSON data in that file
  ```
  
  
2. (Optional) Create a 'Constant.java' file for storing the JSON tags that you want to retrieve.

  Constant.java

  ```
  public class Constant {
    //Tags for JSON
    public static final String JSON_COUNTY = "full_county_name"; //the tag for the full county name
    public static final String JSON_CITY_NAME = "name"; //the tag for the name of the city
    public static final String JSON_LONGITUDE = "primary_longitude"; //the tag for the longitude of the city
    public static final String JSON_LATITUDE = "primary_latitude"; //the tag for the latitude of the city
    public static final String JSON_IOWA = "iowa"; //the tag for the whole array for Iowa (Iowa rocks!)
  }
  ```
  
3. Create a model for the data you want to retrieve from the JSON

  City.java
  
  ```
  public class City {
    private String county; //full_county_name
    private String cityName; //name
    private String longitude; //primary_longitude
    private String latitude; //primary_latitude

    public City(String cityName, String county, String longitude, String latitude){
        this.cityName = cityName;
        this.county = county;
        this.longitude = longitude;
        this.latitude = latitude;
    }

    public String getCityName() {
        return cityName;
    }

    public void setCityName(String cityName) {
        this.cityName = cityName;
    }

    public String getCounty() {
        return county;
    }

    public void setCounty(String county) {
        this.county = county;
    }

    public String getLatitude() {
        return latitude;
    }

    public void setLatitude(String latitude) {
        this.latitude = latitude;
    }

    public String getLongitude() {
        return longitude;
    }

    public void setLongitude(String longitude) {
        this.longitude = longitude;
    }
  }
  ```

4. Create a custom adapter for your model

  CityAdapter.java
  
  ```
  public class CityAdapter extends BaseAdapter {
    private final String TAG = CityAdapter.class.getSimpleName();
    private Activity mContext;
    private List<City> mCityList;
    private static LayoutInflater mInflater = null;

    public CityAdapter(Activity context, City[] cities){
        mContext = context;
        mInflater = (LayoutInflater)context.getSystemService(Context.LAYOUT_INFLATER_SERVICE);
        mCityList = Arrays.asList(cities);
    }
    @Override
    public int getCount() {
        return mCityList.size();
    }

    @Override
    public Object getItem(int position) {
        return mCityList.get(position);
    }

    @Override
    public long getItemId(int i) {
        return 0;
    }

    @Override
    public View getView(int position, View convertView, ViewGroup viewGroup) {
        ViewHolder viewHolder;
        if (convertView == null){
            convertView = mInflater.inflate(R.layout.listview_item, null);
            viewHolder = new ViewHolder(convertView);
            convertView.setTag(viewHolder);
        } else {
            viewHolder = (ViewHolder) convertView.getTag();
        }

        final City city = mCityList.get(position);

        viewHolder.txtCityName.setText(city.getCityName());
        viewHolder.txtCountyName.setText(city.getCounty());
        String longitude = mContext.getResources().getString(R.string.longitude) +
                city.getLongitude();
        viewHolder.txtLongitude.setText(longitude);
        String latitude = mContext.getResources().getString(R.string.latitude) +
                city.getLatitude();
        viewHolder.txtLatitude.setText(latitude);
        convertView.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View view) {
                Toast.makeText(mContext, city.getCityName() + " tapped!", Toast.LENGTH_SHORT).show();
            }
        });

        return convertView;
    }

    public static class ViewHolder{
        TextView txtCityName;
        TextView txtCountyName;
        TextView txtLongitude;
        TextView txtLatitude;
        private ViewHolder(View view){
            txtCityName = (TextView) view.findViewById(R.id.list_item_city_name);
            txtCountyName = (TextView) view.findViewById(R.id.list_item_county_name);
            txtLongitude = (TextView) view.findViewById(R.id.list_item_longitude);
            txtLatitude = (TextView) view.findViewById(R.id.list_item_latitude);
        }

    }
  }
  ```

5. Create your layout files with a listview to display all the data from the JSON file

  activity_main.xml
  
  ```
  <?xml version="1.0" encoding="utf-8"?>
  <FrameLayout
      xmlns:android="http://schemas.android.com/apk/res/android"
      xmlns:tools="http://schemas.android.com/tools"
      android:id="@+id/container_main"
      android:layout_width="match_parent"
      android:layout_height="match_parent"
      tools:context=".MainActivity"
      tools:ignore="MergeRootFrame">

  </FrameLayout>
  ```
  
  fragment_main.xml
  
  ```
  <?xml version="1.0" encoding="utf-8"?>

  <LinearLayout
      xmlns:android="http://schemas.android.com/apk/res/android"
      xmlns:tools="http://schemas.android.com/tools"
      android:orientation="vertical"
      android:layout_width="match_parent"
      android:layout_height="match_parent"
      tools:context=".MainActivity$MainFragment">
      <ListView
          tools:context="com.maheshgaya.android.readfromjson.MainActivity"
          android:id="@+id/listview_main"
          android:layout_width="match_parent"
          android:layout_height="match_parent"
          />

  </LinearLayout>
  ```
  
  listview_item.xml
  
  ```
  <?xml version="1.0" encoding="utf-8"?>

  <LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
      xmlns:tools="http://schemas.android.com/tools"
      android:layout_width="match_parent"
      android:layout_height="wrap_content"
      android:id="@+id/list_item"
      android:padding="@dimen/activity_horizontal_margin"
      android:orientation="vertical">
      <TextView
          android:textColor="@color/colorBlack"
          tools:text="City"
          android:id="@+id/list_item_city_name"
          android:textSize="@dimen/text_title"
          android:layout_width="wrap_content"
          android:layout_height="wrap_content"/>
      <TextView
          tools:text="County"
          android:id="@+id/list_item_county_name"
          android:layout_width="wrap_content"
          android:layout_height="wrap_content"/>

      <TextView
          tools:text="Long: 50.0"
          android:id="@+id/list_item_longitude"
          android:layout_width="wrap_content"
          android:layout_height="wrap_content"/>
      <TextView
          tools:text="Lat: 50.0"
          android:id="@+id/list_item_latitude"
          android:layout_width="wrap_content"
          android:layout_height="wrap_content"/>


  </LinearLayout>
  ```
  
6. Now, create the activity

  MainActivity.java
  
  ```
  public class MainActivity extends AppCompatActivity {

      @Override
      protected void onCreate(Bundle savedInstanceState) {
          super.onCreate(savedInstanceState);
          //this inflates the activity_main.xml
          setContentView(R.layout.activity_main);
          //Then it dynamically adds a fragment to the container_main in the activity_main.xml
          if (savedInstanceState == null) {
              getSupportFragmentManager().beginTransaction()
                      .add(R.id.container_main, new MainFragment())
                      .commit();
          }

      }
  }
  ```
  
7. Next, create the fragment

  MainFragment.java
  
  ```
  public class MainFragment extends Fragment {
      private City[] mCities = {}; //intialize
      private CityAdapter mCityAdapter; //use adapter to populate ListView
      private ListView mListView;

      public MainFragment(){
          //empty constructor required
      }
      @Nullable
      @Override
      public View onCreateView(LayoutInflater inflater, @Nullable ViewGroup container, @Nullable Bundle savedInstanceState) {
          setRetainInstance(true); //this preserves the state of the fragment
          View rootView = inflater.inflate(R.layout.fragment_main, container, false);
          mCityAdapter = new CityAdapter(getActivity(), mCities);
          mListView = (ListView) rootView.findViewById(R.id.listview_main);
          mListView.setAdapter(mCityAdapter);

          return rootView;
      }

      @Override
      public void onStart() {
          super.onStart();
          //get cities
          updateCities();
      }

      public void updateCities(){
          FetchCityTask fetchCityTask = new FetchCityTask();
          fetchCityTask.execute();
      }

      /**
       * Get the cities in a background thread
       * This improves UX
       */
      //AsyncTask<params, progress, result>
      public class FetchCityTask extends AsyncTask<Void, Void, City[]>{

          private final String LOG_TAG = FetchCityTask.class.getSimpleName();
          @Override
          protected City[] doInBackground(Void... voids) {
              //get the cities from CityJsonReader
              List<City> cityList = new CityJsonReader(getActivity()).getCityList();
              //copy cityList into an Array
              City[] cities = cityList.toArray(new City[cityList.size()]);

              return cities;
          }

          @Override
          protected void onPostExecute(City[] results) {
              //if the results from the JSON is not empty, populate the ListView
              if (results != null){
                  mCities = results;
                  try {
                      mCityAdapter = new CityAdapter(getActivity(), mCities);
                      mCityAdapter.notifyDataSetChanged(); //callback to update the data in the adapter
                      mListView.setAdapter(mCityAdapter); //attach the adapter to the listView
                  } catch (UnsupportedOperationException e) {
                      Log.e(LOG_TAG, "onPostExecute: ", e);
                      e.printStackTrace();
                  }

              }
          }
      }
  }
  ```
  

You are all set. You can run your app on an emulator to see your results.

**Note: You can also use AsyncTask to query a live database by using [HttpURLConnection](https://developer.android.com/reference/java/net/HttpURLConnection.html) ** 
