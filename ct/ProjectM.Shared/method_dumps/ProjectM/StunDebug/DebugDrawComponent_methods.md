Type: DebugDrawComponent


	Generated Pseudocode:

	Declaring Type: ProjectM.StunDebug.DebugDrawComponent
	ProjectM.StunDebug.DebugWidget GetWidget(System.String name)
		System.Collections.Generic.Dictionary`2<System.String,ProjectM.StunDebug.DebugWidget> _Widgets = this._Widgets
		throw new System.NullReferenceException()

		if (local3 == 0)
		    ulong local4 = 0
		    return local4
		endif
        
		System.Collections.Generic.Dictionary`2<System.String,ProjectM.StunDebug.DebugWidget> _Widgets2 = this._Widgets

		ProjectM.StunDebug.DebugWidget item = _Widgets2.Item
		ulong local7 = 0

		System.Single time = UnityEngine.Time.time
		item.LastTimeUsed = time
		return item
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.StunDebug.DebugDrawComponent
	System.Void SetTagActive(System.String tag, System.Boolean active)

		[instruction error - managed method being called is null]
		string  = "Default" != 0 ? "Default" : ""
		System.Collections.Generic.HashSet`1<System.String> _ActiveTags = this._ActiveTags

		if (active == False)

		    System.Boolean boolean = _ActiveTags.Remove("Default") //(T item)
		    return
		endif
        

		System.Boolean boolean2 = _ActiveTags.Add("Default") //(T item)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.StunDebug.DebugDrawComponent
	System.Collections.Generic.IEnumerable`1<System.String> GetTags()
		System.Collections.Generic.HashSet`1<System.String> _ExistingTags = this._ExistingTags
		return _ExistingTags



	Generated Pseudocode:

	Declaring Type: ProjectM.StunDebug.DebugDrawComponent
	System.Collections.Generic.IEnumerable`1<System.String> GetActiveTags()
		System.Collections.Generic.HashSet`1<System.String> _ActiveTags = this._ActiveTags
		return _ActiveTags



	Generated Pseudocode:

	Declaring Type: ProjectM.StunDebug.DebugDrawComponent
	System.Void RegisterTag(System.String tag)

		[instruction error - managed method being called is null]
		string  = "Default" != 0 ? "Default" : ""
		System.Collections.Generic.HashSet`1<System.String> _ExistingTags = this._ExistingTags

		System.Boolean boolean = _ExistingTags.Add("Default") //(T item)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.StunDebug.DebugDrawComponent
	System.Boolean IsTagActive(System.String tag)

		[instruction error - managed method being called is null]
		string  = "Default" != 0 ? "Default" : ""
		System.Collections.Generic.HashSet`1<System.String> _ActiveTags = this._ActiveTags

		System.Boolean boolean = _ActiveTags.Contains("Default") //(T item)
		return boolean
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.StunDebug.DebugDrawComponent
	System.Boolean AddWidget(System.String name, ProjectM.StunDebug.DebugWidget widget)
		System.Collections.Generic.Dictionary`2<System.String,ProjectM.StunDebug.DebugWidget> _Widgets = this._Widgets
		throw new System.NullReferenceException()

		if (local4 != 0)
		    ulong local5 = 0
		    return local5
		endif
        
		ulong local6 = 0

		System.Single time = UnityEngine.Time.time
		System.Collections.Generic.Dictionary`2<System.String,ProjectM.StunDebug.DebugWidget> _Widgets2 = this._Widgets
		widget.LastTimeUsed = time
		throw new System.NullReferenceException()
		return True
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.StunDebug.DebugDrawComponent
	System.Void OnGUI()
		. = 18446744073709551614
		ulong local1 = 0
		ulong local2 = 0

		if (this.Active != local1)
		    ulong local3 = 0

		    UnityEngine.Camera main = UnityEngine.Camera.main

		    System.Single nearClipPlane = main.nearClipPlane
		    ulong local7 = 0
		    System.Collections.Generic.Dictionary`2<System.String,ProjectM.StunDebug.DebugWidget> _Widgets = this._Widgets

		    System.Collections.Generic.Dictionary`2/Enumerator<TKey,TValue> enumerator = .GetEnumerator()
		    System.Collections.Generic.KeyValuePair`2<TKey,TValue> current = enumerator.current

		    System.Boolean boolean = .MoveNext()

		    if (boolean != False)
		        ulong local14 = 0

		        System.Int32 width = UnityEngine.Screen.width

		        [instruction error - managed method being called is null]

		        [instruction error - managed method being called is null]

		        if (constant25 > local7)

		            [instruction error - managed method being called is null]
		        endif
                

		        .Dispose()

		        if (local20 != 0)
                    goto INSN_182D346C3
                endif
		    endif
            
		    return
		    throw new System.NullReferenceException()

		    INSN_182D346C3:



	Generated Pseudocode:

	Declaring Type: ProjectM.StunDebug.DebugDrawComponent
	System.Void Start()



	Generated Pseudocode:

	Declaring Type: ProjectM.StunDebug.DebugDrawComponent
	System.Void Update()



	Generated Pseudocode:

	Declaring Type: ProjectM.StunDebug.DebugDrawComponent
	System.Void LateUpdate()
		ulong local2 = 0
		ulong local3 = 0
		ulong local4 = 0

		UnityEngine.Camera main = UnityEngine.Camera.main
		System.Collections.Generic.Dictionary`2<System.String,ProjectM.StunDebug.DebugWidget> _Widgets = this._Widgets

		System.Collections.Generic.Dictionary`2/Enumerator<TKey,TValue> enumerator = .GetEnumerator()
		System.Collections.Generic.KeyValuePair`2<TKey,TValue> current = enumerator.current

		System.Boolean boolean = .MoveNext()

		if (boolean != False)

		    System.Int32 int32 = local2.CompareTo(main) //(Object value)
		endif
        

		.Dispose()

		if (local12 != 0)
            goto INSN_182D34415
        endif

		.Draw(main) //(Camera camera)

		.Update(main) //(Camera camera)
		return
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_182D34415:



	Generated Pseudocode:

	Declaring Type: ProjectM.StunDebug.DebugDrawComponent
	System.Void OnPostRender()
		ProjectM.StunDebug.ModelDrawer _ModelDrawer = this._ModelDrawer

		_ModelDrawer.CleanUp()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.StunDebug.DebugDrawComponent
	System.Void CheckInactiveWidgets()
		. = 18446744073709551614
		ulong local1 = 0
		ulong local2 = 0
		System.Collections.Generic.Dictionary`2<System.String,ProjectM.StunDebug.DebugWidget> _Widgets = this._Widgets

		System.Collections.Generic.Dictionary`2/Enumerator<TKey,TValue> enumerator = .GetEnumerator()
		System.Collections.Generic.KeyValuePair`2<TKey,TValue> current = enumerator.current

		System.Boolean boolean = .MoveNext()

		if (boolean != False)
		    ulong local8 = 0

		    System.Single time = UnityEngine.Time.time

		    if (time > this.TimeoutDuration)
		        System.Collections.Generic.List`1<System.String> _RemoveList = this._RemoveList

		        _RemoveList.Add()
		    endif
            
		    local2 += 1

		    .Dispose()

		    if (constant28 != 0)
                goto INSN_182D33EC7
            endif

		    if (local2 == 0)
                goto INSN_182D33DEF
            endif
		    System.Int32 -1 = 4294967295

		    INSN_182D33DEF:

		    System.Collections.Generic.List`1/Enumerator<T> enumerator2 = .GetEnumerator()

		    System.Boolean boolean2 = .MoveNext()

		    if (boolean2 == False)
                goto INSN_182D33E58
            endif

		    System.Boolean boolean3 = .Remove(local1) //(TKey key)

		    INSN_182D33E58:

		    .Dispose()

		    if (constant45 != 0)
                goto INSN_182D33ED8
            endif

		    .Clear()
		    return
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()

		    INSN_182D33EC7:
		    throw new System.NullReferenceException()

		    INSN_182D33ED8:



	Generated Pseudocode:

	Declaring Type: ProjectM.StunDebug.DebugDrawComponent
	System.Boolean IsWidgetActive(System.String name)
		System.Collections.Generic.Dictionary`2<System.String,ProjectM.StunDebug.DebugWidget> _Widgets = this._Widgets

		System.Boolean boolean = _Widgets.ContainsKey(name) //(TKey key)
		return boolean
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.StunDebug.DebugDrawComponent
	System.Void DrawSphere(UnityEngine.Vector3 position, System.Single radius, UnityEngine.Color color)
		ProjectM.StunDebug.ModelDrawer _ModelDrawer = this._ModelDrawer
		System.Single single = position.z

		_ModelDrawer.DrawSphere()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.StunDebug.DebugDrawComponent
	System.Void DrawCube(UnityEngine.Vector3 position, UnityEngine.Vector3 scale, UnityEngine.Color color)
		ProjectM.StunDebug.ModelDrawer _ModelDrawer = this._ModelDrawer
		System.Single single = scale.z
		System.Single single2 = position.z

		_ModelDrawer.DrawCube()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.StunDebug.DebugDrawComponent
	System.Void DrawString(UnityEngine.Vector3 position, System.String text, UnityEngine.Color color, ProjectM.StunDebug.HudDrawer/ViewSpace viewSpace, System.Int32 fontSize, System.Nullable`1<UnityEngine.Vector2> pivot)
		ProjectM.StunDebug.HudDrawer _HudDrawer = this._HudDrawer
		System.Single single = position.z

		_HudDrawer.DrawString()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.StunDebug.DebugDrawComponent
	System.Void DrawStringOneShot(UnityEngine.Vector3 position, UnityEngine.Vector3 velocity, System.String text, UnityEngine.Color color, System.Single lifetime, ProjectM.StunDebug.HudDrawer/ViewSpace viewSpace, System.Int32 fontSize, System.Nullable`1<UnityEngine.Vector2> pivot)
		ProjectM.StunDebug.HudDrawer _HudDrawer = this._HudDrawer
		. = 0
		System.Single single = velocity.z
		System.Single single2 = position.z

		_HudDrawer.DrawStringOneShot()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.StunDebug.DebugDrawComponent
	System.Void OnDisable()



	Generated Pseudocode:

	Declaring Type: ProjectM.StunDebug.DebugDrawComponent
	System.Void .ctor()
		System.StringComparer _ordinalIgnoreCase = System.StringComparer._ordinalIgnoreCase
		System.Collections.Generic.HashSet`1<System.String> hashSet = new System.Collections.Generic.HashSet`1<System.String>()

		hashSet..ctor(_ordinalIgnoreCase) //(IEqualityComparer`1 comparer)
		this._ActiveTags = hashSet
		System.StringComparer _ordinalIgnoreCase2 = System.StringComparer._ordinalIgnoreCase
		System.Collections.Generic.HashSet`1<System.String> hashSet2 = new System.Collections.Generic.HashSet`1<System.String>()

		hashSet2..ctor(_ordinalIgnoreCase2) //(IEqualityComparer`1 comparer)
		this._ExistingTags = hashSet2
		System.Collections.Generic.Dictionary`2<System.String,ProjectM.StunDebug.DebugWidget> dictionary = new System.Collections.Generic.Dictionary`2<System.String,ProjectM.StunDebug.DebugWidget>()

		dictionary..ctor()
		this._Widgets = dictionary
		System.Collections.Generic.List`1<System.String> list = new System.Collections.Generic.List`1<System.String>()

		list..ctor()
		this._RemoveList = list
		ProjectM.StunDebug.ModelDrawer modelDrawer = new ProjectM.StunDebug.ModelDrawer()

		modelDrawer..ctor()
		this._ModelDrawer = modelDrawer
		ProjectM.StunDebug.HudDrawer hudDrawer = new ProjectM.StunDebug.HudDrawer()

		hudDrawer..ctor()
		this._HudDrawer = hudDrawer
		this.TimeoutDuration = 1

		base..ctor()
		return


