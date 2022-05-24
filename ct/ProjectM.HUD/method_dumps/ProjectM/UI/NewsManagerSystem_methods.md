Type: NewsManagerSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.NewsManagerSystem
	System.Boolean get_DownloadInProgress()
		return 



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.NewsManagerSystem
	System.Boolean get_HasData()
		return 



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.NewsManagerSystem
	System.Int32 get_AdsCount()
		ProjectM.UI.NewsData _NewsData = this._NewsData

		if (_NewsData != 0)
		    System.Collections.Generic.List`1<ProjectM.UI.NewsPanelEntryData> list = _NewsData.Ads

		    if (list != 0)
		        System.Int32 _size = list._size

		        ..ctor(_size) //(T value)
		        return local4
		    endif
            
		    ulong local5 = 0
		    return local5



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.NewsManagerSystem
	System.Int32 get_NewsCount()
		ProjectM.UI.NewsData _NewsData = this._NewsData

		if (_NewsData != 0)
		    System.Collections.Generic.List`1<ProjectM.UI.NewsPanelEntryData> news = _NewsData.News

		    if (news != 0)
		        System.Int32 _size = news._size

		        ..ctor(_size) //(T value)
		        return local4
		    endif
            
		    ulong local5 = 0
		    return local5



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.NewsManagerSystem
	System.Int32 get_CurrentAdsIndex()
		System.Int32 _CurrentAdsIndex = this._CurrentAdsIndex
		return _CurrentAdsIndex



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.NewsManagerSystem
	System.Int32 get_CurrentNewsIndex()
		System.Int32 _CurrentNewsIndex = this._CurrentNewsIndex
		return _CurrentNewsIndex



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.NewsManagerSystem
	System.Single get_AdsProgress()

		if (constant1 == 0)
		endif
        
		System.Int32 _CurrentAdsIndex = this._CurrentAdsIndex
		ulong local2 = 0
		ProjectM.UI.NewsData _NewsData = this._NewsData
		System.Collections.Generic.List`1<ProjectM.UI.NewsPanelEntryData> list = _NewsData.Ads
		ulong local5 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()
		T[] _items = list._items
		T t = _items[_CurrentAdsIndex]
		  = .

		if ( <= local2)
            goto INSN_181E0BB7F
        endif
		System.Single _CurrentAdsProgress = this._CurrentAdsProgress

		System.Single single = UnityEngine.Mathf.Min(1, _CurrentAdsProgress) //(Single a, Single b)

		INSN_181E0BB7F:
		ulong local11 = 0
		return local11
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.NewsManagerSystem
	System.Single get_NewsProgress()
		System.Int32 _CurrentNewsIndex = this._CurrentNewsIndex
		ulong local2 = 0
		ProjectM.UI.NewsData _NewsData = this._NewsData
		System.Collections.Generic.List`1<ProjectM.UI.NewsPanelEntryData> news = _NewsData.News
		ulong local5 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()
		T[] _items = news._items
		T t = _items[_CurrentNewsIndex]
		  = .

		if ( > local2)
		    System.Single _CurrentNewsProgress = this._CurrentNewsProgress

		    System.Single single = UnityEngine.Mathf.Min(1, _CurrentNewsProgress) //(Single a, Single b)
		else
		    ulong local11 = 0
		endif
        
		return local11
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.NewsManagerSystem
	ProjectM.UI.NewsData get_NewsData()
		ProjectM.UI.NewsData _NewsData = this._NewsData
		return _NewsData



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.NewsManagerSystem
	System.Single get_NewsDataTimestamp()
		System.Single _NewsDataTimestamp = this._NewsDataTimestamp
		return _NewsDataTimestamp



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.NewsManagerSystem
	System.Void OnCreate()
		ulong local1 = 0

		ProjectM.ClientSettings clientSettings = ProjectM.SettingsManager.ClientSettings
		ProjectM.GeneralSettings general = clientSettings.General
		System.String newsURL = general.NewsURL
		this._SourceURL = newsURL
		this._AdsProgressionEnabled = True
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.NewsManagerSystem
	System.Void SetAdsProgression(System.Boolean progress)
		this._AdsProgressionEnabled = progress
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.NewsManagerSystem
	System.Void SetNewsProgression(System.Boolean progress)
		this._NewsProgressionEnabled = progress
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.NewsManagerSystem
	System.Void SetNextDownload(System.Single t)
		ulong local2 = 0

		System.Single realtimeSinceStartup = UnityEngine.Time.realtimeSinceStartup
		this._NextDownloadTime = realtimeSinceStartup
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.NewsManagerSystem
	System.Void OnUpdate()
		ulong local1 = 0

		ProjectM.UI.ViewLocation currentView = ProjectM.UI.ViewManager.GetCurrentView()
		this._CurrentView = currentView

		this.UpdateDownloader()

		this.UpdateDisplayProgress()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.NewsManagerSystem
	System.Void UpdateDisplayProgress()

		if (this._NewsData > 0)

		    if (this._CurrentView == 2)
		        ulong local1 = 0

		        if (this._CurrentAdsIndex < local1)

		            System.Int32 adsCount = this.AdsCount

		            if (adsCount > 0)
		                this._CurrentAdsIndex = local1
		                this._CurrentAdsProgress = local1
		            else

		                if (this._AdsProgressionEnabled != local1)

		                    System.Int32 adsCount2 = this.AdsCount

		                    if (adsCount2 > 1)
		                        ulong local7 = 0

		                        System.Single unscaledDeltaTime = UnityEngine.Time.unscaledDeltaTime
		                        ProjectM.UI.NewsData _NewsData = this._NewsData
		                        this._CurrentAdsProgress = unscaledDeltaTime
		                        System.Collections.Generic.List`1<ProjectM.UI.NewsPanelEntryData> list = _NewsData.Ads
		                        System.Int32 _CurrentAdsIndex = this._CurrentAdsIndex
		                        ulong local13 = 0
		                        this._CurrentAdsProgress = local1

		                        System.Int32 adsCount3 = this.AdsCount
		                        System.Int32 local15 = _CurrentAdsIndex + 1
		                        this._CurrentAdsIndex = local13
		                    endif
                            

		                    if (this._CurrentNewsIndex >= local1)
                                goto INSN_181E0B5DB
                            endif

		                    System.Int32 newsCount = this.NewsCount

		                    if (newsCount <= 0)
                                goto INSN_181E0B5DB
                            endif
		                    this._CurrentNewsIndex = local1
		                    this._CurrentNewsProgress = local1
		                endif
                        
		                return

		                INSN_181E0B5DB:

		                if (this._NewsProgressionEnabled == )
                            goto INSN_181E0B5C1
                        endif

		                System.Int32 newsCount2 = this.NewsCount

		                if (newsCount2 <= 1)
                            goto INSN_181E0B5C1
                        endif
		                ulong local21 = 0

		                System.Single unscaledDeltaTime2 = UnityEngine.Time.unscaledDeltaTime
		                ProjectM.UI.NewsData _NewsData2 = this._NewsData
		                this._CurrentNewsProgress = unscaledDeltaTime2
		                System.Collections.Generic.List`1<ProjectM.UI.NewsPanelEntryData> news = _NewsData2.News
		                System.Int32 _CurrentNewsIndex = this._CurrentNewsIndex
		                ulong local27 = 0
		                this._CurrentNewsProgress = 

		                System.Int32 newsCount3 = this.NewsCount
		                System.Int32 local29 = _CurrentNewsIndex + 1
		                this._CurrentNewsIndex = local27
		                throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.NewsManagerSystem
	System.Void SwitchAds(System.Int32 change)
		ulong local3 = 0
		this._CurrentAdsProgress = 0

		System.Int32 adsCount = this.AdsCount
		this._CurrentAdsIndex = local3
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.NewsManagerSystem
	System.Void SwitchNews(System.Int32 change)
		ulong local3 = 0
		this._CurrentNewsProgress = 0

		System.Int32 newsCount = this.NewsCount
		this._CurrentNewsIndex = local3
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.NewsManagerSystem
	System.Int32 mod(System.Int32 x, System.Int32 m)
		return x



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.NewsManagerSystem
	System.Void UpdateDownloader()
		ulong local2 = 0
		UnityEngine.Networking.UnityWebRequest _WebRequest = this._WebRequest

		if (_WebRequest != 0)

		    UnityEngine.Networking.UnityWebRequest/Result result = _WebRequest.result
		    System.Int32 local6 = result.value__

		    if (result != 0)

		        if (result == 1)
		            UnityEngine.Networking.UnityWebRequest _WebRequest2 = this._WebRequest

		            UnityEngine.Networking.DownloadHandler downloadHandler = _WebRequest2.downloadHandler

		            System.String text = downloadHandler.text

		            ProjectM.UI.NewsData newsData = UnityEngine.JsonUtility.FromJson<ProjectM.UI.NewsData>(text) //(String json)

		            newsData.Process(text) //(String rawData)
		            ProjectM.UI.NewsData _NewsData = this._NewsData

		            if (_NewsData != 0)
		                System.String _Hash = newsData._Hash
		                System.String _Hash2 = _NewsData._Hash

		                System.Boolean boolean = System.String.op_Inequality(_Hash2, _Hash) //(String a, String b)

		                if (boolean == False)
                            goto INSN_181E0B792
                        endif
		            endif
                    
		            this._NewsData = newsData
		            ulong local19 = 0

		            System.Single realtimeSinceStartup = UnityEngine.Time.realtimeSinceStartup
		            this._NewsDataTimestamp = realtimeSinceStartup
		            this._CurrentAdsIndex = 18446744073709551615

		            INSN_181E0B792:
		            ulong local22 = 0

		            System.Single realtimeSinceStartup2 = UnityEngine.Time.realtimeSinceStartup
		            this._NextDownloadTime = realtimeSinceStartup2

		            UnityEngine.Debug.LogException()
		            local25 += 1

		            .ClearWebRequest()
		            ulong local29 = 0

		            System.Single realtimeSinceStartup3 = UnityEngine.Time.realtimeSinceStartup

		            if (local2 != 0)
                        goto INSN_181E0BA0A
                    endif

		            if (local25 == 0)
                        goto INSN_181E0B89E
                    endif
		            System.UInt32 local31 = local25 - 1

		            if ( == 323)
                        goto INSN_181E0B95D
                    endif
		        endif
                
		        UnityEngine.Networking.UnityWebRequest _WebRequest3 = this._WebRequest

		        System.String error = _WebRequest3.error

		        System.String string = System.String.Format(" -- DOWNLOAD ERROR ({0}): {1}", result, error) //(String format, Object arg0, Object arg1)

		        UnityEngine.Debug.Log(string) //(Object message)
		        ulong local39 = 0

		        System.Single realtimeSinceStartup4 = UnityEngine.Time.realtimeSinceStartup
		        this._NextDownloadTime = realtimeSinceStartup4
		        UnityEngine.Networking.UnityWebRequest _WebRequest4 = this._WebRequest

		        if (_WebRequest4 == 0)
                    goto INSN_181E0B95D
                endif

		        _WebRequest4.Abort()
		        UnityEngine.Networking.UnityWebRequest _WebRequest5 = this._WebRequest

		        _WebRequest5.Dispose()
		        this._WebRequest = 0
		    endif
            
		    return
		endif
        

		System.Single realtimeSinceStartup5 = UnityEngine.Time.realtimeSinceStartup
		ProjectM.UI.ViewLocation _CurrentView = this._CurrentView

		if (_CurrentView > 1)
            goto INSN_181E0B95D
        endif
		System.String _SourceURL = this._SourceURL

		System.Boolean isNullOrEmpty = System.String.IsNullOrEmpty(_SourceURL) //(String value)

		if (isNullOrEmpty == False)
            goto INSN_181E0B9B8
        endif
		ulong local52 = 0

		System.Single realtimeSinceStartup6 = UnityEngine.Time.realtimeSinceStartup
		this._NextDownloadTime = realtimeSinceStartup6
		return

		INSN_181E0B9B8:
		System.String _SourceURL2 = this._SourceURL

		UnityEngine.Networking.UnityWebRequest unityWebRequest = UnityEngine.Networking.UnityWebRequest.Get(_SourceURL2) //(String uri)
		this._WebRequest = unityWebRequest
		UnityEngine.Networking.UnityWebRequest _WebRequest6 = this._WebRequest

		UnityEngine.Networking.UnityWebRequestAsyncOperation unityWebRequestAsyncOperation = _WebRequest6.SendWebRequest()
		return
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_181E0BA0A:



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.NewsManagerSystem
	System.Void ResetDataTimestamp()
		ulong local1 = 0

		System.Single realtimeSinceStartup = UnityEngine.Time.realtimeSinceStartup
		this._NewsDataTimestamp = realtimeSinceStartup
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.NewsManagerSystem
	System.Void ResetIndexes()
		this._CurrentAdsIndex = 18446744073709551615
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.NewsManagerSystem
	System.Single getTimeNow()
		ulong local1 = 0

		System.Single realtimeSinceStartup = UnityEngine.Time.realtimeSinceStartup
		return realtimeSinceStartup



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.NewsManagerSystem
	System.Void ClearWebRequest()
		UnityEngine.Networking.UnityWebRequest _WebRequest = this._WebRequest

		if (_WebRequest != 0)

		    _WebRequest.Abort()

		    _WebRequest.Dispose()
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.NewsManagerSystem
	System.Void .ctor()
		this.DOWNLOAD_INTERVAL_NORMAL = 900
		this.DOWNLOAD_INTERVAL_ERROR = 120
		this.RETRY_INTERVAL = 5
		this._CurrentAdsIndex = 18446744073709551615

		this.OnCreateForCompiler()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.NewsManagerSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		return


