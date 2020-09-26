一、RadioGroup+Fragment懒加载处理：
1.fragment切换方式一：
`FragmentTransaction transaction = getSupportFragmentManager().beginTransaction();
transaction.add(R.id.home_container, mAuthenFragment);
transaction.add(R.id.home_container, mIdentifyFragment);
transaction.show(mAuthenFragment);      //  默认选中的一页
transaction.hide(mIdentifyFragment);
transaction.commit();  // 提交事务  -----必不可少的一步`

2.fragmeng切换方式二：
`// 保证第一次会显示mAuthenFragment
        if (mAuthenButton.isChecked()) {
            getSupportFragmentManager().beginTransaction().replace(R.id.home_container, mAuthenFragment).commit();
        }
        mRadioGroup.setOnCheckedChangeListener(new RadioGroup.OnCheckedChangeListener() {
            @Override
            public void onCheckedChanged(RadioGroup group, int checkedId) {
//                Log.e("tag", "type====>" + type);
                if (checkedId == R.id.authen_tab) {
                    checkIn = 1;
                    isChecked1 = true;
                    isChecked2 = false;
                    mFragment = mFragments[0];
//                    if (type == 1){
//                        initAuthen();
//                    }
                }else if(checkedId == R.id.identfy_tab){
                    checkIn = 2;
                    isChecked2 = true;
                    isChecked1 = false;
                    mFragment = mFragments[1];
//                    if(type == 2){
//                        initIdentify();
//                    }
                }
                getSupportFragmentManager().beginTransaction().replace(R.id.home_container, mFragment).commit();
            }
        });`
