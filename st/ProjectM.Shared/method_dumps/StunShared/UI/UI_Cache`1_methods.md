Type: UI_Cache`1


	Generated Pseudocode:

	Declaring Type: StunShared.UI.UI_Cache`1
	System.Collections.Generic.List`1<T> get_Elements()
		System.Collections.Generic.List`1<T> Elements = this.<Elements>k__BackingField
		return Elements



	Generated Pseudocode:

	Declaring Type: StunShared.UI.UI_Cache`1
	System.Void set_Elements(System.Collections.Generic.List`1<T> value)
		this.<Elements>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: StunShared.UI.UI_Cache`1
	System.Void .ctor(T prefab, UnityEngine.RectTransform parent, System.Int32 cachedEntries, System.Collections.Generic.List`1<T> preInstantiatedEntries)

		if ( == 1)
		endif
        
		  = new ()
		  = this.
		  = .
		this.<Elements>k__BackingField = 

		base..ctor()
		this.Parent = parent
		this._Prefab = prefab
		this._CachedEntries = cachedEntries

		if (constant6 == 0)
            goto INSN_184F08600
        endif
		  = this.
		  = .
		ulong local6 = 0
		System.Int32 usedElementsLastFrame = this.usedElementsLastFrame

		if (local6 >= usedElementsLastFrame)
            goto INSN_184F08600
        endif
		  = usedElementsLastFrame.
		cachedEntries = usedElementsLastFrame
		usedElementsLastFrame. = local6
		local6 += 1

		INSN_184F08600:

		if (cachedEntries <= 0)
            goto INSN_184F08647
        endif
		  = usedElementsLastFrame.
		  = this.
		  = usedElementsLastFrame.

		if (cachedEntries != 0)
            goto INSN_184F08610
        endif

		INSN_184F08647:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunShared.UI.UI_Cache`1
	System.Void .ctor(UnityEngine.RectTransform parent, T[] prefabs)
		System.Collections.Generic.List`1<T> list = new System.Collections.Generic.List`1<T>()

		list..ctor()
		this.<Elements>k__BackingField = list

		base..ctor()
		this.Parent = parent



	Generated Pseudocode:

	Declaring Type: StunShared.UI.UI_Cache`1
	System.Void SetParent(UnityEngine.RectTransform parent)
		this.Parent = parent



	Generated Pseudocode:

	Declaring Type: StunShared.UI.UI_Cache`1
	System.Void StartUpdate()
		this.usedElementIndex = 0
		return



	Generated Pseudocode:

	Declaring Type: StunShared.UI.UI_Cache`1
	System.Boolean GetElement(T& element, System.Int32 index)
		System.Int32 usedElementIndex = this.usedElementIndex

		System.Collections.Generic.List`1<T> elements = this.get_Elements()

		System.Int32 count = elements.get_Count()

		T t = this.InstantiateElement()
		element. = t
		return True
		  = .
		  = .
		element. = True
		  = .
		 += 1
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunShared.UI.UI_Cache`1
	T InstantiateElement()
		UnityEngine.RectTransform parent = this.Parent
		T _Prefab = this._Prefab

		T t = StunShared.UI.UIHelper.InstantiatePrefabUnderAnchor(_Prefab, parent) //(T prefab, RectTransform anchor)

		System.Collections.Generic.List`1<T> elements = this.get_Elements()

		System.Int32 count = elements.get_Count()
		t. = count

		System.Collections.Generic.List`1<T> elements2 = this.get_Elements()

		elements2.Add(t) //(T )
		return t
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunShared.UI.UI_Cache`1
	System.Void EndUpdate()
		System.Int32 usedElementsLastFrame = this.usedElementsLastFrame
		System.Int32 usedElementIndex = this.usedElementIndex
		System.Int32 local3 = usedElementsLastFrame - 1

		if (usedElementsLastFrame > usedElementIndex)

		    System.Collections.Generic.List`1<T> elements = this.get_Elements()

		    T item = elements.get_Item(local3) //(Int32 )
		    ulong local6 = 0

		    StunShared.UI.UIHelper.SetActive(item, local6) //(T behaviour, Boolean isActive)
		    System.Int32 usedElementIndex2 = this.usedElementIndex

		    if (local3 < usedElementIndex2)
		    endif
            
		    this.usedElementsLastFrame = usedElementIndex
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunShared.UI.UI_Cache`1
	System.Void Destroy()
		ulong local1 = 0

		System.Collections.Generic.List`1<T> elements = this.get_Elements()

		System.Int32 count = elements.get_Count()

		if (local1 < count)

		    System.Collections.Generic.List`1<T> elements2 = this.get_Elements()

		    T item = elements2.get_Item(local1) //(Int32 )

		    System.Boolean boolean = UnityEngine.Object.op_Equality()

		    if (boolean == False)

		        System.Collections.Generic.List`1<T> elements3 = this.get_Elements()

		        T item2 = elements3.get_Item(local1) //(Int32 )

		        UnityEngine.GameObject gameObject = item2.gameObject

		        UnityEngine.Object.Destroy(gameObject) //(Object obj)
		    endif
            
		    local1 += 1
		endif
        

		System.Collections.Generic.List`1<T> elements4 = this.get_Elements()

		System.Collections.Generic.IEnumerator`1<T> enumerator = elements4.GetEnumerator()
		return
		throw new System.NullReferenceException()


