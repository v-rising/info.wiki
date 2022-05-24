Type: ServerListComponent


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ServerListComponent
	System.Void Awake()
		ProjectM.UI.SimpleStunButton refreshListButton = this.RefreshListButton
		ProjectM.UI.SimpleStunButton/ButtonClickedEvent m_OnClick = refreshListButton.m_OnClick
		UnityEngine.Events.UnityAction unityAction = new UnityEngine.Events.UnityAction()

		unityAction..ctor(this, {'OnButtonClick_RefreshList' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		m_OnClick.AddListener(unityAction) //(UnityAction call)
		ProjectM.UI.SimpleStunButton joinServerButton = this.JoinServerButton
		ProjectM.UI.SimpleStunButton/ButtonClickedEvent m_OnClick2 = joinServerButton.m_OnClick
		UnityEngine.Events.UnityAction unityAction2 = new UnityEngine.Events.UnityAction()

		unityAction2..ctor(this, {'OnButtonClick_JoinServer' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		m_OnClick2.AddListener(unityAction2) //(UnityAction call)
		UnityEngine.UI.Toggle hideFullServersCheckbox = this.HideFullServersCheckbox
		UnityEngine.UI.Toggle/ToggleEvent onValueChanged = hideFullServersCheckbox.onValueChanged
		UnityEngine.Events.UnityAction`1<System.Boolean> unityAction3 = new UnityEngine.Events.UnityAction`1<System.Boolean>()

		unityAction3..ctor(this, {'OnValueChange_HideServers' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		onValueChanged.AddListener(unityAction3) //(UnityAction`1 call)
		UnityEngine.UI.Toggle hideFullServersCheckbox2 = this.HideFullServersCheckbox
		ulong local15 = 0

		ProjectM.ClientSettings clientSettings = ProjectM.SettingsManager.ClientSettings
		ProjectM.GameClientSettings gameClient = clientSettings.GameClient
		System.Boolean hideFullServers = gameClient.HideFullServers

		hideFullServersCheckbox2.SetIsOnWithoutNotify(hideFullServers) //(Boolean value)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ServerListComponent
	System.Void OnValueChange_HideServers(System.Boolean boolValue)

		if (constant1 == 0)
		endif
        

		System.String string = .ToString()

		System.String string2 = System.String.Concat("Toggle: ", string) //(String str0, String str1)

		UnityEngine.Debug.Log(string2) //(Object message)
		ulong local7 = 0

		ProjectM.ClientSettings clientSettings = ProjectM.SettingsManager.ClientSettings
		ProjectM.GameClientSettings gameClient = clientSettings.GameClient
		gameClient.HideFullServers = 0
		ulong local10 = 0

		ProjectM.ClientSettings clientSettings2 = ProjectM.SettingsManager.ClientSettings
		ulong local12 = 0
		System.String localPath = ProjectM.ClientSettings.LocalPath

		clientSettings2.SaveToPath(localPath, True, local12) //(String path, Boolean removeDefaultValues, Boolean saveWholeFile)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ServerListComponent
	System.Void Start()
		StunShared.UI.UI_Cache`1<ProjectM.UI.ServerListEntryComponent> uI_Cache = new StunShared.UI.UI_Cache`1<ProjectM.UI.ServerListEntryComponent>()

		uI_Cache..ctor()
		this._Entries = uI_Cache
		ProjectM.UI.ServerListEntryComponent _SelectedEntry = this._SelectedEntry
		ulong local8 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(_SelectedEntry, local8) //(Object x, Object y)

		if (boolean != False)
		    ProjectM.UI.ServerListEntryComponent _SelectedEntry2 = this._SelectedEntry
		    _SelectedEntry2._Selected = False
		endif
        
		ulong local12 = 0

		System.Int32 networkVersion = GameVersionUtils.GetNetworkVersion()
		this._ClientNetworkVersion = networkVersion
		ProjectM.Network.DiscoveryClient discoveryClient = new ProjectM.Network.DiscoveryClient()

		discoveryClient..ctor()
		this._DiscoveryClient = discoveryClient
		ulong local16 = 0

		ProjectM.ClientSettings clientSettings = ProjectM.SettingsManager.ClientSettings
		ProjectM.GameClientSettings gameClient = clientSettings.GameClient
		System.Boolean discoverLocalPeers = gameClient.DiscoverLocalPeers

		this.RefreshList(discoverLocalPeers) //(Boolean discoverLocalPeers)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ServerListComponent
	System.Void OnDestroy()

		if (this != 0)

		    this.Abort()

		    this.Dispose()
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ServerListComponent
	System.Void OnButtonClick_RefreshList()
		ulong local1 = 0

		ProjectM.ClientSettings clientSettings = ProjectM.SettingsManager.ClientSettings
		ProjectM.GameClientSettings gameClient = clientSettings.GameClient
		System.Boolean discoverLocalPeers = gameClient.DiscoverLocalPeers

		this.RefreshList(discoverLocalPeers) //(Boolean discoverLocalPeers)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ServerListComponent
	System.Void OnButtonClick_JoinServer()
		ProjectM.UI.ServerListEntryComponent _SelectedEntry = this._SelectedEntry
		ulong local3 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(_SelectedEntry, local3) //(Object x, Object y)

		if (boolean == False)
		    ProjectM.UI.ServerListEntryComponent _SelectedEntry2 = this._SelectedEntry

		    System.String string = System.String.Concat()

		    UnityEngine.Debug.Log(string) //(Object message)
		    ulong local10 = 0

		    Stunlock.Network.ConnectAddress connectAddress = Stunlock.Network.ConnectAddress.CreateLidgrenIPv4()
		      = connectAddress.
		    System.Byte byte0028 = connectAddress.Address.bytes.byte0028

		    ProjectM.UI.GameHelper.LaunchGame()
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ServerListComponent
	System.Void SendDiscoveryStuff(System.Boolean discoverLocalPeers)
		ulong local2 = 0

		System.Single time = UnityEngine.Time.time
		ProjectM.Network.DiscoveryClient _DiscoveryClient = this._DiscoveryClient
		this._SendDiscoveryTime = time

		_DiscoveryClient.ClearFoundServers()
		System.Collections.Generic.List`1<ProjectM.Network.ServerInfo> _LocalServerList = this._LocalServerList

		_LocalServerList.Clear()
		System.Collections.Generic.List`1<ProjectM.Network.ServerInfo> _LocalServerList2 = this._LocalServerList

		this.AddFromLocalConfigFile(_LocalServerList2) //(List`1 serverList)
		ulong local9 = 0

		System.Single realtimeSinceStartup = UnityEngine.Time.realtimeSinceStartup
		System.Single _DownloadedServerListTime = this._DownloadedServerListTime
		ulong local12 = 0

		if (local12 <= _DownloadedServerListTime)

		    if (realtimeSinceStartup <= _DownloadedServerListTime)

		        UnityEngine.Debug.Log("Using cached DownloadedServerList!") //(Object message)
		        System.Collections.Generic.List`1<ProjectM.Network.ServerInfo> _DownloadedServerList = this._DownloadedServerList

		        this.SendDiscoveryMessages(_DownloadedServerList, discoverLocalPeers) //(List`1 serverList, Boolean discoverLocalPeers)
		    else
		        System.Collections.Generic.List`1<ProjectM.Network.ServerInfo> _DownloadedServerList2 = this._DownloadedServerList

		        _DownloadedServerList2.Clear()

		        UnityEngine.Debug.Log("StartFetchServerListURL") //(Object message)
		        ulong local18 = 0

		        ProjectM.ClientSettings clientSettings = ProjectM.SettingsManager.ClientSettings

		        if (clientSettings != 0)
		            ProjectM.GameClientSettings gameClient = clientSettings.GameClient

		            if (gameClient != 0)
		            else
		                ulong local22 = 0
		            endif
                    

		            System.Boolean isNullOrWhiteSpace = System.String.IsNullOrWhiteSpace(local22) //(String value)

		            if (isNullOrWhiteSpace != False)
                        goto INSN_180C3C0A1
                    endif

		            if (local22 == 0)
                        goto INSN_180C3C078
                    endif

		            local22.Abort()

		            local22.Dispose()

		            INSN_180C3C078:

		            UnityEngine.Networking.UnityWebRequest unityWebRequest = UnityEngine.Networking.UnityWebRequest.Get(local22) //(String uri)
		            this._WebRequest = unityWebRequest

		            UnityEngine.Networking.UnityWebRequestAsyncOperation unityWebRequestAsyncOperation = .SendWebRequest()

		            INSN_180C3C0A1:

		            UnityEngine.Debug.Log("No ServerListURL defined!") //(Object message)
		        endif
                
		        System.Collections.Generic.List`1<ProjectM.Network.ServerInfo> _LocalServerList3 = this._LocalServerList

		        if (discoverLocalPeers == False)
                    goto INSN_180C3C0F0
                endif

		        this.SendDiscoveryMessages(_LocalServerList3, discoverLocalPeers) //(List`1 serverList, Boolean discoverLocalPeers)

		        INSN_180C3C0F0:
		        return
		        throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ServerListComponent
	System.Void SendDiscoveryMessages(System.Collections.Generic.List`1<ProjectM.Network.ServerInfo> serverList, System.Boolean discoverLocalPeers)
		ulong local3 = 0

		Unity.Entities.World defaultWorld = ProjectM.WorldUtility.DefaultWorld

		if (defaultWorld != 0)

		    ProjectM.Auth.SteamPlatformSystem existingSystem = defaultWorld.GetExistingSystem<ProjectM.Auth.SteamPlatformSystem>()

		    if (existingSystem != 0)

		        System.UInt64 userID = existingSystem.UserID
		        ulong local8 = 0

		        ..ctor(userID) //(T value)
		    else
		        ulong local9 = 0
		    endif
            
		    ProjectM.Network.DiscoveryClient _DiscoveryClient = this._DiscoveryClient

		    _DiscoveryClient.SendDiscoveryMessages()
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ServerListComponent
	System.Void StartFetchServerListURL()

		UnityEngine.Debug.Log("StartFetchServerListURL") //(Object message)
		ulong local2 = 0

		ProjectM.ClientSettings clientSettings = ProjectM.SettingsManager.ClientSettings

		if (clientSettings != 0)
		    ProjectM.GameClientSettings gameClient = clientSettings.GameClient

		    if (gameClient != 0)
		    else
		        ulong local6 = 0
		    endif
            

		    System.Boolean isNullOrWhiteSpace = System.String.IsNullOrWhiteSpace(local6) //(String value)

		    if (isNullOrWhiteSpace != False)
                goto INSN_180C3C20C
            endif

		    if (constant15 == 0)
                goto INSN_180C3C1DB
            endif

		    .Abort()

		    .Dispose()

		    INSN_180C3C1DB:

		    UnityEngine.Networking.UnityWebRequest unityWebRequest = UnityEngine.Networking.UnityWebRequest.Get(local6) //(String uri)
		    this. = unityWebRequest

		    UnityEngine.Networking.UnityWebRequestAsyncOperation unityWebRequestAsyncOperation = .SendWebRequest()
		    return

		    INSN_180C3C20C:

		    UnityEngine.Debug.Log("No ServerListURL defined!") //(Object message)
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ServerListComponent
	System.Void ClearWebRequest()

		if (this != 0)

		    this.Abort()

		    this.Dispose()
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ServerListComponent
	System.Void AddFromLocalConfigFile(System.Collections.Generic.List`1<ProjectM.Network.ServerInfo> serverList)
		ulong local3 = 0

		System.String dataPath = UnityEngine.Application.dataPath

		System.String string = System.IO.Path.Combine(dataPath, "server-list.cfg") //(String path1, String path2)

		System.Boolean boolean = System.IO.File.Exists(string) //(String path)

		if (boolean != False)
		    System.IO.FileInfo fileInfo = new System.IO.FileInfo()

		    fileInfo..ctor(string) //(String fileName)

		    System.Int64 length = fileInfo.Length

		    if (length <= constant19)
                goto INSN_180C3B3EA
            endif

		    System.String string2 = System.String.Format("Skipped loading server addresses from {0} because the file is larger than the arbitrary max size of {1} bytes.", string, local14) //(String format, Object arg0, Object arg1)

		    UnityEngine.Debug.LogWarning(string2) //(Object message)
		endif
        

		UnityEngine.Debug.LogException()
		return

		INSN_180C3B3EA:

		System.String string3 = System.IO.File.ReadAllText(string) //(String path)

		System.String string4 = System.String.Concat("ServerList File Content: ", string3) //(String str0, String str1)

		UnityEngine.Debug.Log(string4) //(Object message)

		this.AddServersToList(string3, serverList) //(String fileContent, List`1 serverList)
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ServerListComponent
	System.Void AddServersToList(System.String fileContent, System.Collections.Generic.List`1<ProjectM.Network.ServerInfo> serverList)
		ulong local3 = 0

		System.Boolean isNullOrWhiteSpace = System.String.IsNullOrWhiteSpace(fileContent) //(String value)

		if (isNullOrWhiteSpace == False)
		    System.Int32 1 = 1
		    System.Char[] local6 = new System.Char[0]
		    System.Int32 2 = 2
		    local6[0] = 58
		    System.Char[] local7 = new System.Char[0]
		    local7[0] = 10
		    local7[0] = 13
		    System.Int32 1 = 1

		    System.String[] stringArray = fileContent.Split(local7, 1) //(Char[] separator, StringSplitOptions options)
		    System.Int32 length = stringArray.Length

		    if (local3 < length)
		        System.String string = stringArray[local3]

		        System.Boolean isNullOrWhiteSpace2 = System.String.IsNullOrWhiteSpace(string) //(String value)

		        if (isNullOrWhiteSpace2 == False)

		            System.String string2 = string.Trim()

		            System.Boolean boolean = string2.StartsWith("#") //(String value)

		            if (boolean == False)

		                if (string2.m_stringLength > 0)

		                    System.Boolean boolean2 = string2.Contains(":") //(String value)

		                    if (boolean2 != False)
		                        System.Int32 2 = 2

		                        System.String[] stringArray2 = string2.Split(local6, 2) //(Char[] separator, Int32 count)

		                        if (stringArray2 != 0)

		                            if (stringArray2.Length == 2)
		                                System.String local22 = stringArray2[1]
		                                System.String local23 = stringArray2[0]

		                                System.Boolean boolean3 = System.Int32.TryParse(local22, local3) //(String s, Int32& result)

		                                if (boolean3 != False)

		                                    System.Boolean boolean4 = ProjectM.Network.ServerInfo.TryCreate(local23, local3, local3) //(String ip, Int32 port, ServerInfo& output)

		                                    if (boolean4 != False)

		                                        serverList.Add(local3) //(T item)
		                                    endif
                                            
		                                    local3 += 1
		                                endif
                                        
		                            endif
                                    
		                            return
		                            throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ServerListComponent
	System.Void AddFromAsset(System.Collections.Generic.List`1<ProjectM.Network.ServerInfo> serverInfos)
		ulong local3 = 0
		ulong local4 = 0
		System.Collections.Generic.List`1<ProjectM.UI.ServerListDataEntry> servers = this.Servers

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		if (boolean != False)
		      = local3.
		      = local3.

		    System.Boolean boolean2 = ProjectM.Network.ServerInfo.TryCreate()

		    if (boolean2 != False)

		        serverInfos.Add(local4) //(T item)
		    endif
            

		    .Dispose()

		    if (local11 != 0)
                goto INSN_180C3B20F
            endif
		    return
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()

		    INSN_180C3B20F:



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ServerListComponent
	System.Void RefreshList(System.Boolean discoverLocalPeers)
		ProjectM.UI.ServerListEntryComponent _SelectedEntry = this._SelectedEntry
		ulong local4 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(_SelectedEntry, local4) //(Object x, Object y)

		if (boolean != False)
		    ProjectM.UI.ServerListEntryComponent _SelectedEntry2 = this._SelectedEntry
		    _SelectedEntry2._Selected = False
		    this._SelectedEntry = 0
		    this._SelectedIndex = 4294967295
		endif
        

		this.SendDiscoveryStuff(discoverLocalPeers) //(Boolean discoverLocalPeers)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ServerListComponent
	System.Void Update()
		ulong local7 = 0
		StunShared.UI.UI_Cache`1<ProjectM.UI.ServerListEntryComponent> _Entries = this._Entries

		_Entries.StartUpdate()
		ProjectM.Network.DiscoveryClient _DiscoveryClient = this._DiscoveryClient

		if (_DiscoveryClient != 0)

		    _DiscoveryClient.Update()
		    System.Collections.Generic.List`1<ProjectM.Network.ServerDiscoveryData> serverDiscoveryDatas = this.serverDiscoveryDatas

		    serverDiscoveryDatas.Clear()
		    ulong local12 = 0

		    ProjectM.ClientSettings clientSettings = ProjectM.SettingsManager.ClientSettings
		    ProjectM.GameClientSettings gameClient = clientSettings.GameClient
		    System.Boolean hideFullServers = gameClient.HideFullServers
		    System.Boolean hideWrongVersion = gameClient.HideWrongVersion
		    ProjectM.Network.DiscoveryClient _DiscoveryClient2 = this._DiscoveryClient
		    System.Collections.Generic.Dictionary`2<System.Net.IPEndPoint,ProjectM.Network.ServerDiscoveryData> foundServers = _DiscoveryClient2.FoundServers

		    System.Collections.Generic.Dictionary`2/Enumerator<TKey,TValue> enumerator = .GetEnumerator()

		    System.Boolean boolean = .MoveNext()

		    if (boolean != False)

		        if (hideFullServers != False)

		            if ( < constant52)
		            endif
                    

		            if (hideWrongVersion != False)
		                System.Int32 _ClientNetworkVersion = this._ClientNetworkVersion

		                if ( == _ClientNetworkVersion)
		                endif
                        
		                System.Collections.Generic.List`1<ProjectM.Network.ServerDiscoveryData> serverDiscoveryDatas2 = this.serverDiscoveryDatas

		                serverDiscoveryDatas2.Add()
		            endif
                    
		            local7 += 1
		            ulong local26 = 0

		            .Dispose()

		            if (constant60 != 0)
                        goto INSN_180C3CDC7
                    endif

		            if (local7 == 0)
                        goto INSN_180C3C77F
                    endif
		            System.Int32 -1 = 4294967295

		            INSN_180C3C77F:
		            System.Comparison`1<ProjectM.Network.ServerDiscoveryData> <>9__34_0 = ProjectM.UI.ServerListComponent/<>c.<>9__34_0

		            if (<>9__34_0 != 0)
                        goto INSN_180C3C827
                    endif
		            ProjectM.UI.ServerListComponent/<>c <>c = ProjectM.UI.ServerListComponent/<>c.<>9
		            System.Comparison`1<ProjectM.Network.ServerDiscoveryData> comparison = new System.Comparison`1<ProjectM.Network.ServerDiscoveryData>()

		            comparison..ctor(<>c, {'<Update>b__34_0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		             += 8
		            ProjectM.UI.ServerListComponent/<>c.<>9 = comparison

		            INSN_180C3C827:

		            hideWrongVersion.Sort(comparison) //(Comparison`1 comparison)

		            System.Collections.Generic.List`1/Enumerator<T> enumerator2 = .GetEnumerator()

		            System.Boolean boolean2 = .MoveNext()

		            if (boolean2 == False)
                        goto INSN_180C3C976
                    endif
		            ulong local34 = 0

		            System.Boolean element = .GetElement(local7, local34) //(T& element, Int32 index)

		            local7.SetData()
		            System.Action`2<ProjectM.UI.ServerListEntryComponent,System.Int32> action = new System.Action`2<ProjectM.UI.ServerListEntryComponent,System.Int32>()

		            action..ctor()
		            System.Int32 264 = 264
		            local26 += 1

		            INSN_180C3C976:

		            .Dispose()

		            if (constant109 != 0)
                        goto INSN_180C3CDE2
                    endif
		        endif
                
		        StunShared.UI.UI_Cache`1<ProjectM.UI.ServerListEntryComponent> _Entries2 = this._Entries

		        _Entries2.EndUpdate()

		        if (_Entries2 == 0)
                    goto INSN_180C3CAEE
                endif

		        System.UInt64 downloadedBytes = _Entries2.downloadedBytes

		        if (downloadedBytes > 0x2800)
                    goto INSN_180C3CD09
                endif

		        System.Boolean isDone = _Entries2.isDone

		        if (isDone != False)
                    goto INSN_180C3CB7D
                endif

		        UnityEngine.Networking.UnityWebRequest/Result result = _Entries2.result

		        if (result == 0)
                    goto INSN_180C3CAEE
                endif

		        UnityEngine.Networking.UnityWebRequest/Result result2 = _Entries2.result

		        if (result2 == 1)
                    goto INSN_180C3CAEE
                endif

		        UnityEngine.Networking.UnityWebRequest/Result result3 = _Entries2.result

		        System.Int64 responseCode = .responseCode

		        System.String string = System.String.Format("There was an error downloading server list! Result: {0}, ResponseCode: {1}", result3, responseCode) //(String format, Object arg0, Object arg1)

		        UnityEngine.Debug.LogWarning(string) //(Object message)

		        this.OnDestroy()

		        INSN_180C3CAEE:
		        ProjectM.UI.SimpleStunButton joinServerButton = this.JoinServerButton
		        ProjectM.UI.ServerListEntryComponent _SelectedEntry = this._SelectedEntry
		        ulong local60 = 0

		        System.Boolean boolean3 = UnityEngine.Object.op_Inequality(_SelectedEntry, local60) //(Object x, Object y)

		        joinServerButton.interactable = boolean3
		        ProjectM.UI.SimpleStunButton refreshListButton = this.RefreshListButton
		        ulong local64 = 0

		        System.Single time = UnityEngine.Time.time
		        System.Single _SendDiscoveryTime = this._SendDiscoveryTime

		        refreshListButton.interactable = boolean3
		        return

		        INSN_180C3CB7D:

		        UnityEngine.Networking.UnityWebRequest/Result result4 = refreshListButton.result

		        if (result4 == 1)
                    goto INSN_180C3CC3B
                endif

		        UnityEngine.Networking.UnityWebRequest/Result result5 = .result

		        System.Int64 responseCode2 = .responseCode

		        System.String string2 = System.String.Format("There was an error downloading server list! Result: {0}, ResponseCode: {1}", result5, responseCode2) //(String format, Object arg0, Object arg1)

		        UnityEngine.Debug.LogWarning(string2) //(Object message)

		        INSN_180C3CC3B:

		        [instruction error - managed method being called is null]

		        [instruction error - managed method being called is null]

		        System.String string3 = System.String.Concat("ServerList Web Content: ", string2) //(String str0, String str1)

		        UnityEngine.Debug.Log(string3) //(Object message)
		        System.Collections.Generic.List`1<ProjectM.Network.ServerInfo> _DownloadedServerList = this._DownloadedServerList

		        this.AddServersToList(string2, _DownloadedServerList) //(String fileContent, List`1 serverList)
		        ulong local85 = 0
		        System.Collections.Generic.List`1<ProjectM.Network.ServerInfo> _DownloadedServerList2 = this._DownloadedServerList

		        this.SendDiscoveryMessages(_DownloadedServerList2, local85) //(List`1 serverList, Boolean discoverLocalPeers)
		        ulong local87 = 0

		        System.Single realtimeSinceStartup = UnityEngine.Time.realtimeSinceStartup
		        this._DownloadedServerListTime = realtimeSinceStartup

		        if (constant167 == 0)
                    goto INSN_180C3CAEE
                endif

		        .Abort()

		        .Dispose()
		        _SelectedEntry. = local7

		        INSN_180C3CD09:

		        System.UInt64 downloadedBytes2 = _SelectedEntry.downloadedBytes

		        System.String string4 = System.String.Format("While downloading server list file, we have read more ({0} bytes) than the maximum allowed size ({1} bytes)! Aborting download!", downloadedBytes2, local95) //(String format, Object arg0, Object arg1)

		        UnityEngine.Debug.LogWarning(string4) //(Object message)

		        if (constant182 == 0)
                    goto INSN_180C3CAEE
                endif

		        .Abort()
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()

		        INSN_180C3CDC7:
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()

		        INSN_180C3CDE2:



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ServerListComponent
	System.Void OnEntrySelected(ProjectM.UI.ServerListEntryComponent entry, System.Int32 index)
		ProjectM.UI.ServerListEntryComponent _SelectedEntry = this._SelectedEntry
		ulong local5 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(_SelectedEntry, local5) //(Object x, Object y)

		if (boolean != False)
		    ProjectM.UI.ServerListEntryComponent _SelectedEntry2 = this._SelectedEntry
		    _SelectedEntry2._Selected = False
		endif
        
		ProjectM.UI.ServerListEntryComponent _SelectedEntry3 = this._SelectedEntry

		System.Boolean boolean2 = UnityEngine.Object.op_Inequality(_SelectedEntry3, entry) //(Object x, Object y)

		if (boolean2 != False)
            goto INSN_180C3BB9F
        endif
		this._SelectedEntry = 0
		this._SelectedIndex = 4294967295
		return

		INSN_180C3BB9F:
		boolean2. = 1
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ServerListComponent
	System.Void .ctor()
		System.Collections.Generic.List`1<ProjectM.Network.ServerInfo> list = new System.Collections.Generic.List`1<ProjectM.Network.ServerInfo>()

		list..ctor()
		this._LocalServerList = list
		System.Collections.Generic.List`1<ProjectM.Network.ServerInfo> list2 = new System.Collections.Generic.List`1<ProjectM.Network.ServerInfo>()

		list2..ctor()
		this._DownloadedServerList = list2
		this._DownloadedServerListTime = -1
		System.Collections.Generic.List`1<ProjectM.Network.ServerDiscoveryData> list3 = new System.Collections.Generic.List`1<ProjectM.Network.ServerDiscoveryData>()

		list3..ctor()
		this.serverDiscoveryDatas = list3

		base..ctor()
		return


