While I am at work I do not have access to a Mac or the theos build system so I will be putting notes here. 
## 9/23
[`SPUISearchViewController`](https://github.com/nst/iOS-Runtime-Headers/blob/master/PrivateFrameworks/SpotlightUI.framework/SPUISearchViewController.h) is new and very interesting. 

It looks like the view controller can have multiple sources. 

    unsigned int _currentPresentationSource;
    - (unsigned int)currentPresentationSource;
    - (void)willBeginPresentingAnimated:(BOOL)arg1 fromSource:(unsigned int)arg2;
However, this could be due to the swipe down or swipe left functionality. 

Launching apps from Spotlight will be easier now since the following exists:

     + (void)openApplicationWithBundleID:(id)arg1;
     + (void)openApplicationWithBundleID:(id)arg1 continuationAction:(id)arg2 completionHandler:(id /* block */)arg3;`
     - (void)openURL:(id)arg1;

Rows appear to be expandable now. Not sure if this is common knowledge as I don't use iOS 9 much. No idea what a "sideways row" is though. Actually, shouldn't sections be expandable and not rows?

     - (id)resultsForRow:(int)arg1 inSection:(int)arg2 expanded:(BOOL)arg3;
     - (id)resultsForRowsInSection:(int)arg1 expanded:(BOOL)arg2;
     - (id)resultsForRowsInSection:(int)arg1 stopAfterRow:(int)arg2 expanded:(BOOL)arg3;
     - (BOOL)expandableSidewaysRowExistsInSection:(int)arg1;
     - (int)maxUnexpandedRowsInSection:(int)arg1;
     - (BOOL)shouldHideExpandabilityOfSections;

Setting the table view for ListLauncher might be useful

     - (void)setTableViewShown:(BOOL)arg1;

Hopefully rotation will be better
  
     - (BOOL)spotlightIsInactiveAndRotating;

Since I think Searchlight for iOS 8 had some memory issues these might be of use:

     - (void)clearPurgeableMemoryForNonVisibleTableViewCells;
     - (void)didReceiveMemoryWarning;

## 9/25
So sections are expandable and collapsible. News is expandable for example. When you search, mail is as well. It does not show a count, so I might have to add that, and it isn't fully collapsable - it shows a minimum.

![Spotlight Show More](http://i.imgur.com/pX2iCR2.jpg?1)
