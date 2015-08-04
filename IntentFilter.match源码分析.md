# 主流程
* 主线流程：先match action, 再match data, 最后match category
* 时序图![match_main](https://github.com/cheyiliu/All-in-One/blob/master/res/android_intentfilter_match/match_main.jpg)
* 简化后的代码
   ```
public final int match(String action, String type, String scheme,
            Uri data, Set<String> categories, String logTag) {
        if (action != null && !matchAction(action)) {
            return NO_MATCH_ACTION;
        }

        int dataMatch = matchData(type, scheme, data);
        if (dataMatch < 0) {
            return dataMatch;
        }

        String categoryMismatch = matchCategories(categories);
        if (categoryMismatch != null) {
            return NO_MATCH_CATEGORY;
        }

        return dataMatch;
    }
   ```

# 子流程
* 先易后难，先看match action和match category，最后看match data

### match action
* 这个子流程很简单，只判断action是否包含在intent filter
* 代码
   ```
    public final boolean matchAction(String action) {
        return hasAction(action);
    }

    public final boolean hasAction(String action) {
        return action != null && mActions.contains(action);
    }
   ```
