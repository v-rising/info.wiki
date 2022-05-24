Type: NewsPanel


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.NewsPanel
	System.Void Awake()
		StunShared.UI.UI_Cache`1<ProjectM.UI.NewsPanelEntry> uI_Cache = new StunShared.UI.UI_Cache`1<ProjectM.UI.NewsPanelEntry>()

		uI_Cache..ctor()
		this._AdsEntries = uI_Cache
		StunShared.UI.UI_Cache`1<ProjectM.UI.NewsPanelEntry> uI_Cache2 = new StunShared.UI.UI_Cache`1<ProjectM.UI.NewsPanelEntry>()

		uI_Cache2..ctor()
		this._NewsEntries = uI_Cache2
		UnityEngine.CanvasGroup canvasGroup = this.CanvasGroup
		ulong local14 = 0

		canvasGroup.alpha = local14

		if (this._NewsManagerSystem == 0)

		    Unity.Entities.World world = ProjectM.WorldUtility.FindWorld("Default World", True) //(String name, Boolean includeInactive)

		    if (world != 0)

		        ProjectM.UI.NewsManagerSystem existingSystem = world.GetExistingSystem<ProjectM.UI.NewsManagerSystem>()
		        this._NewsManagerSystem = existingSystem
		    endif
            
		    ProjectM.UI.NewsManagerSystem _NewsManagerSystem = this._NewsManagerSystem

		    if (_NewsManagerSystem == 0)
                goto INSN_181E0D38B
            endif
		    ulong local19 = 0

		    System.Single realtimeSinceStartup = UnityEngine.Time.realtimeSinceStartup
		    _NewsManagerSystem._NewsDataTimestamp = realtimeSinceStartup

		    INSN_181E0D38B:
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.NewsPanel
	System.Boolean TryGetSystem(ProjectM.UI.NewsManagerSystem& system)

		if (this._NewsManagerSystem == 0)

		    Unity.Entities.World world = ProjectM.WorldUtility.FindWorld("Default World", True) //(String name, Boolean includeInactive)

		    if (world != 0)

		        ProjectM.UI.NewsManagerSystem existingSystem = world.GetExistingSystem<ProjectM.UI.NewsManagerSystem>()
		        this._NewsManagerSystem = existingSystem
		    endif
            
		    ProjectM.UI.NewsManagerSystem _NewsManagerSystem = this._NewsManagerSystem
		    system. = _NewsManagerSystem
		    return "Default World"



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.NewsPanel
	System.Void Update()
		. = 18446744073709551614
		ulong local1 = 0
		ulong local2 = 0
		ProjectM.UI.NewsPanel/<>c__DisplayClass14_0 enumeratorInstance = new ProjectM.UI.NewsPanel/<>c__DisplayClass14_0()

		enumeratorInstance..ctor()

		System.Boolean boolean = this.TryGetSystem()

		if (boolean != False)
		    ProjectM.UI.NewsManagerSystem system = enumeratorInstance.system
		    ProjectM.UI.NewsData _NewsData = system._NewsData
		    StunShared.UI.UI_Cache`1<ProjectM.UI.NewsPanelEntry> _AdsEntries = this._AdsEntries

		    _AdsEntries.StartUpdate()
		    StunShared.UI.UI_Cache`1<ProjectM.UI.NewsPanelEntry> _NewsEntries = this._NewsEntries

		    _NewsEntries.StartUpdate()

		    if (_NewsData != 0)
		        ulong local11 = 0

		        System.Single realtimeSinceStartup = UnityEngine.Time.realtimeSinceStartup
		        ProjectM.UI.NewsManagerSystem system2 = enumeratorInstance.system
		        ulong local16 = 0
		        ulong local17 = 0

		        System.Single single = System.Math.Max(realtimeSinceStartup, local17) //(Single val1, Single val2)
		        System.Single local19 = single * 4
		        UnityEngine.CanvasGroup canvasGroup = this.CanvasGroup
		        ulong local22 = 0

		        System.Single single2 = UnityEngine.Mathf.Lerp(local22, 1, local19) //(Single a, Single b, Single t)

		        canvasGroup.alpha = single2
		        System.Collections.Generic.List`1<ProjectM.UI.NewsPanelEntryData> list = _NewsData.Ads

		        System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		        System.Boolean boolean2 = .MoveNext()

		        if (boolean2 != False)
		            StunShared.UI.UI_Cache`1<ProjectM.UI.NewsPanelEntry> _AdsEntries2 = this._AdsEntries
		            ulong local30 = 0

		            System.Boolean element = _AdsEntries2.GetElement(local2, local30) //(T& element, Int32 index)
		            local2 += 1
		            ProjectM.UI.NewsManagerSystem system3 = enumeratorInstance.system
		            System.Boolean local33 = local2 == system3._CurrentAdsIndex

		            System.Int32 adsCount = system3.AdsCount
		            System.Boolean local36 = adsCount > 1
		            ProjectM.UI.NewsManagerSystem system4 = enumeratorInstance.system

		            if (constant51 == 0)
		            endif
                    
		            System.Int32 _CurrentAdsIndex = system4._CurrentAdsIndex
		            ProjectM.UI.NewsData _NewsData2 = system4._NewsData
		            System.Collections.Generic.List`1<ProjectM.UI.NewsPanelEntryData> list2 = _NewsData2.Ads
		            ulong local41 = 0

		            System.ThrowHelper.ThrowArgumentOutOfRangeException()
		            T[] _items = list2._items
		            T t = _items[_CurrentAdsIndex]
		              = .

		            if (constant41 <= local16)
                        goto INSN_181E0D8B1
                    endif
		            System.Single _CurrentAdsProgress = system4._CurrentAdsProgress

		            System.Single single3 = UnityEngine.Mathf.Min(1, _CurrentAdsProgress) //(Single a, Single b)
		            realtimeSinceStartup = single3

		            INSN_181E0D8B1:
		            ProjectM.UI.NewsManagerSystem system5 = enumeratorInstance.system
		            System.Action`1<System.Boolean> action = new System.Action`1<System.Boolean>()

		            action..ctor(system5, {'SetAdsProgression' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		            System.Action <>9__0 = enumeratorInstance.<>9__0

		            if (<>9__0 != 0)
                        goto INSN_181E0D91D
                    endif
		            System.Action action2 = new System.Action()

		            action2..ctor(enumeratorInstance, {'<Update>b__0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		            enumeratorInstance.<>9__0 = action2

		            INSN_181E0D91D:
		            System.Action <>9__1 = enumeratorInstance.<>9__1

		            if (<>9__1 != 0)
                        goto INSN_181E0D95A
                    endif
		            System.Action action3 = new System.Action()

		            action3..ctor(enumeratorInstance, {'<Update>b__1' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		            enumeratorInstance.<>9__1 = action3

		            INSN_181E0D95A:

		            local2.SetData()
		        endif
                
		        local2 += 1
		        ulong local56 = 0
		        ulong local58 = 0

		        .Dispose()

		        if (constant73 != 0)
                    goto INSN_181E0DEB3
                endif

		        if (local2 == 0)
                    goto INSN_181E0DA4D
                endif
		        System.Int32 -1 = 4294967295

		        INSN_181E0DA4D:
		        System.Collections.Generic.List`1<ProjectM.UI.NewsPanelEntryData> news = _NewsData.News

		        System.Collections.Generic.List`1/Enumerator<T> enumerator2 = .GetEnumerator()

		        System.Boolean boolean3 = .MoveNext()

		        if (boolean3 == False)
                    goto INSN_181E0DD18
                endif
		        ulong local65 = 0

		        System.Boolean element2 = .GetElement(local2, local65) //(T& element, Int32 index)
		        local56 += 1
		        ProjectM.UI.NewsManagerSystem system6 = enumeratorInstance.system
		        System.Boolean local68 = local56 == system6._CurrentNewsIndex
		        ProjectM.UI.NewsData _NewsData3 = system6._NewsData

		        if (_NewsData3 == 0)
                    goto INSN_181E0DB75
                endif
		        System.Collections.Generic.List`1<ProjectM.UI.NewsPanelEntryData> news2 = _NewsData3.News

		        if (news2 == 0)
                    goto INSN_181E0DB75
                endif
		        System.Int32 _size = news2._size

		        ..ctor(_size) //(T value)

		        INSN_181E0DB75:
		        System.Boolean local72 = local56 > 1
		        ProjectM.UI.NewsManagerSystem system7 = enumeratorInstance.system
		        System.Int32 _CurrentNewsIndex = system7._CurrentNewsIndex
		        ProjectM.UI.NewsData _NewsData4 = system7._NewsData
		        System.Collections.Generic.List`1<ProjectM.UI.NewsPanelEntryData> news3 = _NewsData4.News
		        ulong local77 = 0

		        System.ThrowHelper.ThrowArgumentOutOfRangeException()
		        T[] _items2 = news3._items
		        T t2 = _items2[_CurrentNewsIndex]
		          = .

		        if (constant86 <= local58)
                    goto INSN_181E0DC19
                endif
		        System.Single _CurrentNewsProgress = system7._CurrentNewsProgress

		        System.Single single4 = UnityEngine.Mathf.Min(1, _CurrentNewsProgress) //(Single a, Single b)
		        realtimeSinceStartup = single4

		        INSN_181E0DC19:
		        ProjectM.UI.NewsManagerSystem system8 = enumeratorInstance.system
		        System.Action`1<System.Boolean> action4 = new System.Action`1<System.Boolean>()

		        action4..ctor(system8, {'SetNewsProgression' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		        System.Action <>9__2 = enumeratorInstance.<>9__2

		        if (<>9__2 != 0)
                    goto INSN_181E0DC85
                endif
		        System.Action action5 = new System.Action()

		        action5..ctor(enumeratorInstance, {'<Update>b__2' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		        enumeratorInstance.<>9__2 = action5

		        INSN_181E0DC85:
		        System.Action <>9__3 = enumeratorInstance.<>9__3

		        if (<>9__3 != 0)
                    goto INSN_181E0DCC2
                endif
		        System.Action action6 = new System.Action()

		        action6..ctor(enumeratorInstance, {'<Update>b__3' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		        enumeratorInstance.<>9__3 = action6

		        INSN_181E0DCC2:

		        local2.SetData()

		        INSN_181E0DD18:
		        local60 += 1

		        .Dispose()

		        if (local56 != 0)
                    goto INSN_181E0DEE7
                endif

		        if (local60 == 0)
                    goto INSN_181E0DD85
                endif
		        System.Int32 local94 = local60 - 1

		        if ( == 593)
                    goto INSN_181E0DD9D
                endif
		    else
		        ulong local95 = 0
		    endif
            
		    UnityEngine.CanvasGroup canvasGroup2 = this.CanvasGroup

		    canvasGroup2.alpha = local95

		    INSN_181E0DD9D:
		    StunShared.UI.UI_Cache`1<ProjectM.UI.NewsPanelEntry> _AdsEntries3 = this._AdsEntries

		    _AdsEntries3.EndUpdate()
		    StunShared.UI.UI_Cache`1<ProjectM.UI.NewsPanelEntry> _NewsEntries2 = this._NewsEntries

		    _NewsEntries2.EndUpdate()
		    ProjectM.UI.SimpleStunButton readMoreNewsButton = this.ReadMoreNewsButton

		    if (readMoreNewsButton.IsHovered == False)
                goto INSN_181E0DE48
            endif
		    StunLocalization.LocalizationKey lK_OpenLinkInBrowser = this.LK_OpenLinkInBrowser

		    UnityEngine.Transform transform = readMoreNewsButton.transform

		    UnityEngine.Vector3 position = .position
		    System.Single single5 = position.z

		    ProjectM.UI.TooltipManagerComponent.SetTooltip()

		    INSN_181E0DE48:
		    return
		endif
        
		UnityEngine.CanvasGroup canvasGroup3 = this.CanvasGroup
		ulong local109 = 0

		canvasGroup3.alpha = local109
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_181E0DEB3:
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_181E0DEE7:



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.NewsPanel
	System.Void ShowTooltipIfHovered(ProjectM.UI.SimpleStunButton button, StunLocalization.LocalizationKey key)

		if (button.IsHovered != False)

		    UnityEngine.Transform transform = button.transform

		    UnityEngine.Vector3 position = .position
		    System.Single single = position.z
		    System.Int32 5 = 5

		    ProjectM.UI.TooltipManagerComponent.SetTooltip()
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.NewsPanel
	System.Void .ctor()

		base..ctor()
		return


