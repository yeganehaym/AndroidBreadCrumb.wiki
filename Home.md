# Welcome to the AndroidBreadCumb wiki!


![](http://s1.upload7.ir/downloads/KEtHSjKtXSQTq5dgaepNe5AQzAenYpcA/Screenshot_2015-09-01-19-26-44.jpeg)

breadcumb of above created by this code in one of my project

`

   protected AndBreadCumb breadCumb;
   protected static List<AndBreadCumbItem> items;
protected void PrepareBreadCumb()
    {
        if(breadCumb!=null)return;

        breadCumb=new AndBreadCumb(getActivity());
        AndBreadCumbItem homeItem=new AndBreadCumbItem(0,"صفحه اصلی");
        LinearLayout layout=(LinearLayout)getActivity().findViewById(R.id.breadcumblayout);
        layout.setPadding(8, 8, 8, 8);
        breadCumb.setLayout(layout);
        breadCumb.AddNewItem(homeItem);
        breadCumb.setTextSize(26);
        breadCumb.SetTinyNextNodeImage(R.drawable.arrow);
        breadCumb.SetViewStyleId(R.drawable.list_item_style);
        boolean rtl=true;
        breadCumb.setRTL(rtl);
        breadCumb.setOnTextViewUpdate(new ITextViewUpdate() {
            @Override
            public TextView UpdateTextView(Context context, TextView tv) {
                tv.setTextColor(context
                        .getResources().getColor(R.color.BreadCumbTextColor));
                //custom font
                tv.setTypeface(new FontSystem().get_General_Font(context));
                return tv;
            }
        });
        if(items!=null && items.size()>0)
        {
            for (AndBreadCumbItem item:items)
            {
                breadCumb.AddNewItem(item);
            }
        }

    }
`
