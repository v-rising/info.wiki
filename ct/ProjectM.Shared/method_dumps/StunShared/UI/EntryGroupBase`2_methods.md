Type: EntryGroupBase`2


	Generated Pseudocode:

	Declaring Type: StunShared.UI.EntryGroupBase`2
	StunShared.UI.UI_Cache`1<T> get_EntryCache()
		StunShared.UI.UI_Cache`1<T> _EntryCache = this._EntryCache
		return _EntryCache



	Generated Pseudocode:

	Declaring Type: StunShared.UI.EntryGroupBase`2
	UnityEngine.RectTransform get_Parent()
		StunShared.UI.UI_Cache`1<T> _EntryCache = this._EntryCache
		UnityEngine.RectTransform parent = _EntryCache.Parent
		return parent
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunShared.UI.EntryGroupBase`2
	T GetEntry(System.Int32 index)

		StunShared.UI.UI_Cache`1<T> entryCache = this.get_EntryCache()

		System.Collections.Generic.List`1<T> elements = entryCache.get_Elements()

		System.Int32 count = elements.get_Count()

		if (index < count)

		    StunShared.UI.UI_Cache`1<T> entryCache2 = this.get_EntryCache()

		    System.Collections.Generic.List`1<T> elements2 = entryCache2.get_Elements()

		    System.Collections.Generic.IEnumerator`1<T> enumerator = elements2.GetEnumerator()
		    return enumerator
		endif
        
		ulong local8 = 0
		return local8
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunShared.UI.EntryGroupBase`2
	System.Int32 get_StartIndex()
		ulong local1 = 0
		return local1



	Generated Pseudocode:

	Declaring Type: StunShared.UI.EntryGroupBase`2
	System.Int32 get_EndIndex()
		return -1



	Generated Pseudocode:

	Declaring Type: StunShared.UI.EntryGroupBase`2
	System.Void .ctor(T prefab, UnityEngine.RectTransform parent, System.Int32 cachedEntries, System.Collections.Generic.List`1<T> preInstantiatedEntries)
		ulong local5 = 0

		base..ctor()
		StunShared.UI.UI_Cache`1<T> _EntryCache = this._EntryCache

		if ( == 1)
		endif
        
		  = new ()
		  = _EntryCache.
		  = local5.
		this._EntryCache = Object

		UnityEngine.UI.LayoutGroup component = parent.GetComponent<UnityEngine.UI.LayoutGroup>()
		this._CachedLayoutGroup = component

		UnityEngine.UI.ContentSizeFitter component2 = parent.GetComponent<UnityEngine.UI.ContentSizeFitter>()
		this._CachedVerticalContentSizeFitter = component2

		System.Boolean boolean = UnityEngine.Object.op_Inequality()
		ulong local13 = 0

		if (boolean == False)
            goto INSN_182C068A6
        endif

		if ( == 2)
            goto INSN_182C068A6
        endif
		this._CachedVerticalContentSizeFitter = local13

		INSN_182C068A6:

		UnityEngine.UI.ContentSizeFitter component3 = parent.GetComponent<UnityEngine.UI.ContentSizeFitter>()
		this._CachedHorizontalContentSizeFitter = component3
		ulong local17 = 0

		System.Boolean boolean2 = UnityEngine.Object.op_Inequality(parent, local17) //(Object x, Object y)

		if (boolean2 == False)
            goto INSN_182C0692E
        endif

		if ( == local13)
            goto INSN_182C0692E
        endif
		this._CachedLayoutGroup = local13
		this._CachedHorizontalContentSizeFitter = local13
		this._CachedVerticalContentSizeFitter = local13

		INSN_182C0692E:
		this._CachedLayoutGroup = local13
		this._CachedHorizontalContentSizeFitter = local13
		this._CachedVerticalContentSizeFitter = local13
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunShared.UI.EntryGroupBase`2
	System.Void RefreshEntries(Unity.Collections.NativeArray`1<E> entryData)
		System.Int32 m_Length = entryData.m_Length

		if (m_Length == )

		    UnityEngine.RectTransform parent = this.get_Parent()

		    UnityEngine.GameObject gameObject = parent.gameObject

		    System.Boolean activeInHierarchy = gameObject.activeInHierarchy

		    if (activeInHierarchy != False)
		        UnityEngine.UI.ContentSizeFitter _CachedVerticalContentSizeFitter = this._CachedVerticalContentSizeFitter
		        ulong local11 = 0

		        System.Boolean boolean = UnityEngine.Object.op_Inequality(_CachedVerticalContentSizeFitter, local11) //(Object x, Object y)

		        if (boolean != False)
		            UnityEngine.UI.ContentSizeFitter _CachedVerticalContentSizeFitter2 = this._CachedVerticalContentSizeFitter
		            ulong local15 = 0

		            _CachedVerticalContentSizeFitter2.verticalFit = local15
		        endif
                
		        UnityEngine.UI.ContentSizeFitter _CachedHorizontalContentSizeFitter = this._CachedHorizontalContentSizeFitter
		        ulong local18 = 0

		        System.Boolean boolean2 = UnityEngine.Object.op_Inequality(_CachedHorizontalContentSizeFitter, local18) //(Object x, Object y)

		        if (boolean2 == False)
                    goto INSN_182C05B44
                endif
		        UnityEngine.UI.ContentSizeFitter _CachedHorizontalContentSizeFitter2 = this._CachedHorizontalContentSizeFitter
		        ulong local22 = 0

		        _CachedHorizontalContentSizeFitter2.horizontalFit = local22

		        INSN_182C05B44:
		        UnityEngine.UI.LayoutGroup _CachedLayoutGroup = this._CachedLayoutGroup
		        ulong local25 = 0

		        System.Boolean boolean3 = UnityEngine.Object.op_Inequality(_CachedLayoutGroup, local25) //(Object x, Object y)

		        if (boolean3 == False)
                    goto INSN_182C05C71
                endif
		        UnityEngine.UI.LayoutGroup _CachedLayoutGroup2 = this._CachedLayoutGroup
		    else
		        UnityEngine.UI.ContentSizeFitter _CachedVerticalContentSizeFitter3 = this._CachedVerticalContentSizeFitter
		        ulong local31 = 0

		        System.Boolean boolean4 = UnityEngine.Object.op_Inequality(_CachedVerticalContentSizeFitter3, local31) //(Object x, Object y)

		        if (boolean4 != False)
		            UnityEngine.UI.ContentSizeFitter _CachedVerticalContentSizeFitter4 = this._CachedVerticalContentSizeFitter
		            System.Int32 2 = 2

		            _CachedVerticalContentSizeFitter4.verticalFit = 2
		        endif
                
		        UnityEngine.UI.ContentSizeFitter _CachedHorizontalContentSizeFitter3 = this._CachedHorizontalContentSizeFitter
		        ulong local37 = 0

		        System.Boolean boolean5 = UnityEngine.Object.op_Inequality(_CachedHorizontalContentSizeFitter3, local37) //(Object x, Object y)

		        if (boolean5 == False)
                    goto INSN_182C05C27
                endif
		        UnityEngine.UI.ContentSizeFitter _CachedHorizontalContentSizeFitter4 = this._CachedHorizontalContentSizeFitter
		        System.Int32 2 = 2

		        _CachedHorizontalContentSizeFitter4.horizontalFit = 2

		        INSN_182C05C27:
		        UnityEngine.UI.LayoutGroup _CachedLayoutGroup3 = this._CachedLayoutGroup
		        ulong local43 = 0

		        System.Boolean boolean6 = UnityEngine.Object.op_Inequality(_CachedLayoutGroup3, local43) //(Object x, Object y)

		        if (boolean6 == False)
                    goto INSN_182C05C71
                endif
		        UnityEngine.UI.LayoutGroup _CachedLayoutGroup4 = this._CachedLayoutGroup
		        System.Int64 local46 = 1
		    endif
            

		    _CachedLayoutGroup4.enabled = local46

		    INSN_182C05C71:
		    StunShared.UI.UI_Cache`1<T> _EntryCache = this._EntryCache

		    _EntryCache.StartUpdate()

		    System.Int32 startIndex = this.StartIndex

		    System.Int32 endIndex = this.EndIndex

		    System.Int32 endIndex2 = this.EndIndex
		    if (endIndex2 == -1) endIndex = m_Length

		    if (startIndex >= endIndex)
                goto INSN_182C05DD2
            endif

		    while (startIndex < m_Length)
		        StunShared.UI.UI_Cache`1<T> _EntryCache2 = this._EntryCache

		        System.Boolean element = _EntryCache2.GetElement()

		        if (element != False)
		            System.Action`2<T,E> onEntryInitialized = this.OnEntryInitialized

		            if (onEntryInitialized != 0)

		                onEntryInitialized.Invoke()
		            endif
                    
		            System.Action`2<T,E> onEntryUpdate = this.OnEntryUpdate

		            if (onEntryUpdate == 0)
                        goto INSN_182C05DC2
                    endif

		            onEntryUpdate.Invoke()

		            INSN_182C05DC2:
		            startIndex += 1
		            m_Length += 40
		        endwhile
                
		        StunShared.UI.UI_Cache`1<T> _EntryCache3 = this._EntryCache
		        this._PreviousLength = endIndex

		        _EntryCache3.EndUpdate()
		        return
		        throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunShared.UI.EntryGroupBase`2
	System.Void RefreshEntries(System.Collections.Generic.List`1<E> entryData)

		System.Int32 count = entryData.get_Count()

		if (count == )

		    UnityEngine.RectTransform parent = this.get_Parent()

		    UnityEngine.GameObject gameObject = parent.gameObject

		    System.Boolean activeInHierarchy = gameObject.activeInHierarchy

		    if (activeInHierarchy != False)
		        UnityEngine.UI.ContentSizeFitter _CachedVerticalContentSizeFitter = this._CachedVerticalContentSizeFitter
		        ulong local11 = 0

		        System.Boolean boolean = UnityEngine.Object.op_Inequality(_CachedVerticalContentSizeFitter, local11) //(Object x, Object y)

		        if (boolean != False)
		            UnityEngine.UI.ContentSizeFitter _CachedVerticalContentSizeFitter2 = this._CachedVerticalContentSizeFitter
		            ulong local15 = 0

		            _CachedVerticalContentSizeFitter2.verticalFit = local15
		        endif
                
		        UnityEngine.UI.ContentSizeFitter _CachedHorizontalContentSizeFitter = this._CachedHorizontalContentSizeFitter
		        ulong local18 = 0

		        System.Boolean boolean2 = UnityEngine.Object.op_Inequality(_CachedHorizontalContentSizeFitter, local18) //(Object x, Object y)

		        if (boolean2 == False)
                    goto INSN_182C0152D
                endif
		        UnityEngine.UI.ContentSizeFitter _CachedHorizontalContentSizeFitter2 = this._CachedHorizontalContentSizeFitter
		        ulong local22 = 0

		        _CachedHorizontalContentSizeFitter2.horizontalFit = local22

		        INSN_182C0152D:
		        UnityEngine.UI.LayoutGroup _CachedLayoutGroup = this._CachedLayoutGroup
		        ulong local25 = 0

		        System.Boolean boolean3 = UnityEngine.Object.op_Inequality(_CachedLayoutGroup, local25) //(Object x, Object y)

		        if (boolean3 == False)
                    goto INSN_182C0165A
                endif
		        UnityEngine.UI.LayoutGroup _CachedLayoutGroup2 = this._CachedLayoutGroup
		    else
		        UnityEngine.UI.ContentSizeFitter _CachedVerticalContentSizeFitter3 = this._CachedVerticalContentSizeFitter
		        ulong local31 = 0

		        System.Boolean boolean4 = UnityEngine.Object.op_Inequality(_CachedVerticalContentSizeFitter3, local31) //(Object x, Object y)

		        if (boolean4 != False)
		            UnityEngine.UI.ContentSizeFitter _CachedVerticalContentSizeFitter4 = this._CachedVerticalContentSizeFitter
		            System.Int32 2 = 2

		            _CachedVerticalContentSizeFitter4.verticalFit = 2
		        endif
                
		        UnityEngine.UI.ContentSizeFitter _CachedHorizontalContentSizeFitter3 = this._CachedHorizontalContentSizeFitter
		        ulong local37 = 0

		        System.Boolean boolean5 = UnityEngine.Object.op_Inequality(_CachedHorizontalContentSizeFitter3, local37) //(Object x, Object y)

		        if (boolean5 == False)
                    goto INSN_182C01610
                endif
		        UnityEngine.UI.ContentSizeFitter _CachedHorizontalContentSizeFitter4 = this._CachedHorizontalContentSizeFitter
		        System.Int32 2 = 2

		        _CachedHorizontalContentSizeFitter4.horizontalFit = 2

		        INSN_182C01610:
		        UnityEngine.UI.LayoutGroup _CachedLayoutGroup3 = this._CachedLayoutGroup
		        ulong local43 = 0

		        System.Boolean boolean6 = UnityEngine.Object.op_Inequality(_CachedLayoutGroup3, local43) //(Object x, Object y)

		        if (boolean6 == False)
                    goto INSN_182C0165A
                endif
		        UnityEngine.UI.LayoutGroup _CachedLayoutGroup4 = this._CachedLayoutGroup
		    endif
            

		    _CachedLayoutGroup4.enabled = True

		    INSN_182C0165A:
		    StunShared.UI.UI_Cache`1<T> _EntryCache = this._EntryCache

		    _EntryCache.StartUpdate()

		    System.Int32 startIndex = this.StartIndex

		    System.Int32 endIndex = this.EndIndex

		    System.Int32 endIndex2 = this.EndIndex

		    if (endIndex2 != -1)
                goto INSN_182C016DA
            endif

		    System.Int32 count2 = entryData.get_Count()
		    endIndex = count2

		    INSN_182C016DA:

		    if (startIndex >= endIndex)
                goto INSN_182C017F2
            endif

		    System.Int32 count3 = entryData.get_Count()

		    if (startIndex >= count3)
                goto INSN_182C017F2
            endif
		    StunShared.UI.UI_Cache`1<T> _EntryCache2 = this._EntryCache

		    System.Boolean element = _EntryCache2.GetElement()

		    if (element == False)
                goto INSN_182C01784
            endif
		    System.Action`2<T,E> onEntryInitialized = this.OnEntryInitialized

		    if (onEntryInitialized == 0)
                goto INSN_182C01784
            endif

		    E item = entryData.get_Item(startIndex) //(Int32 )

		    onEntryInitialized.Invoke(local2, item) //(T1 , T2 )

		    INSN_182C01784:

		    System.Int32 count4 = entryData.get_Count()

		    if (startIndex >= count4)
                goto INSN_182C017E7
            endif
		    System.Action`2<T,E> onEntryUpdate = this.OnEntryUpdate

		    if (onEntryUpdate == 0)
                goto INSN_182C017E7
            endif

		    E item2 = entryData.get_Item(startIndex) //(Int32 )

		    onEntryUpdate.Invoke(local2, item2) //(T1 , T2 )

		    INSN_182C017E7:
		    startIndex += 1

		    INSN_182C017F2:
		    StunShared.UI.UI_Cache`1<T> _EntryCache3 = this._EntryCache
		    this._PreviousLength = endIndex

		    _EntryCache3.EndUpdate()
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunShared.UI.EntryGroupBase`2
	System.Void Destroy()
		StunShared.UI.UI_Cache`1<T> _EntryCache = this._EntryCache

		_EntryCache.CalculateLayoutInputHorizontal()
		return
		throw new System.NullReferenceException()


