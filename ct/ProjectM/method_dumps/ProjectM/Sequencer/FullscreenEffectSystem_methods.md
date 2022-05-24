Type: FullscreenEffectSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.FullscreenEffectSystem
	System.Void OnCreate()
		UnityEngine.GameObject gameObject = new UnityEngine.GameObject()

		gameObject..ctor("FullscreenEffects") //(String name)

		UnityEngine.Object.DontDestroyOnLoad(gameObject) //(Object target)

		UnityEngine.Transform transform = gameObject.transform
		this._VolumeParent = transform
		System.Collections.Generic.List`1<UnityEngine.Rendering.Volume> list = new System.Collections.Generic.List`1<UnityEngine.Rendering.Volume>()

		list..ctor()
		this._Volumes = list
		System.Collections.Generic.List`1<ProjectM.Sequencer.FullscreenEffectSystem/Active> list2 = new System.Collections.Generic.List`1<ProjectM.Sequencer.FullscreenEffectSystem/Active>()

		list2..ctor()
		this._Active = list2
		System.Collections.Generic.List`1<ProjectM.Sequencer.FullscreenEffectSystem/Entry> list3 = new System.Collections.Generic.List`1<ProjectM.Sequencer.FullscreenEffectSystem/Entry>()

		list3..ctor()
		this._Entries = list3
		System.Collections.Generic.List`1<ProjectM.Sequencer.FullscreenEffectSystem/Entry> list4 = new System.Collections.Generic.List`1<ProjectM.Sequencer.FullscreenEffectSystem/Entry>()

		list4..ctor()
		this._LastFrameEntries = list4
		System.Collections.Generic.List`1<ProjectM.Sequencer.FullscreenEffectSystem/FadeOut> list5 = new System.Collections.Generic.List`1<ProjectM.Sequencer.FullscreenEffectSystem/FadeOut>()

		list5..ctor()
		this._FadingOut = list5
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.FullscreenEffectSystem
	System.Void AddFullscreenEffect(ProjectM.Sequencer.FullscreenEffectSystem/Entry entry)
		System.Collections.Generic.List`1<ProjectM.Sequencer.FullscreenEffectSystem/Entry> _Entries = this._Entries
		System.Single weight = entry.Weight

		_Entries.Add()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.FullscreenEffectSystem
	System.Void OnDestroy()
		UnityEngine.Transform _VolumeParent = this._VolumeParent
		ulong local3 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(_VolumeParent, local3) //(Object x, Object y)

		if (boolean != False)
		    UnityEngine.Transform _VolumeParent2 = this._VolumeParent

		    UnityEngine.GameObject gameObject = _VolumeParent2.gameObject

		    UnityEngine.Object.Destroy(gameObject) //(Object obj)
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.FullscreenEffectSystem
	System.Void OnUpdate()
		. = 18446744073709551614
		ulong local1 = 0
		ulong local2 = 0
		ulong local3 = 0

		System.Single time = UnityEngine.Time.time
		System.Collections.Generic.List`1<ProjectM.Sequencer.FullscreenEffectSystem/Entry> _LastFrameEntries = this._LastFrameEntries

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()
		T current = enumerator.current
		  = enumerator.
		ulong local10 = 0

		System.Boolean boolean = .MoveNext()

		if (boolean != False)

		    if (local9 > local10)

		        System.Boolean boolean2 = this.EntryExistsThisFrame()

		        if (boolean2 == False)
		            System.Collections.Generic.List`1<ProjectM.Sequencer.FullscreenEffectSystem/FadeOut> _FadingOut = this._FadingOut

		            _FadingOut.Add()
		        endif
                
		        local2 += 1
		        ulong local17 = 0
		        ulong local18 = 0

		        .Dispose()

		        if (constant42 != 0)
                    goto INSN_182268398
                endif

		        if (local2 == 0)
                    goto INSN_182267E0F
                endif
		        System.Int32 -1 = 4294967295

		        INSN_182267E0F:
		        System.Comparison`1<ProjectM.Sequencer.FullscreenEffectSystem/Entry> comparison = new System.Comparison`1<ProjectM.Sequencer.FullscreenEffectSystem/Entry>()

		        comparison..ctor()

		        comparison.Sort(comparison) //(Comparison`1 comparison)

		        comparison.Clear()
		          = comparison.
		        ulong local21 = 0

		        System.ThrowHelper.ThrowArgumentOutOfRangeException()

		        if (time >= 1)
                    goto INSN_182267F8A
                endif
		          =  * .

		        .Add()

		        INSN_182267F8A:

		        .RemoveAt(local24) //(Int32 index)

		        System.Collections.Generic.List`1/Enumerator<T> enumerator2 = .GetEnumerator()
		        T current2 = enumerator2.current
		          = enumerator2.

		        System.Boolean boolean3 = .MoveNext()

		        if (boolean3 == False)
                    goto INSN_1822680D5
                endif

		        if (local28 <= local18)
                    goto INSN_182268052
                endif

		        System.Single single = UnityEngine.Mathf.Clamp01(time) //(Single value)

		        INSN_182268052:

		        .Add(current2) //(T item)

		        INSN_1822680D5:
		        local19 += 1
		        ulong local35 = 0

		        .Dispose()

		        if (constant80 != 0)
                    goto INSN_1822683BB
                endif

		        if (local19 == 0)
                    goto INSN_182268134
                endif
		        System.Int32 local36 = local19 - 1

		        if ( == 573)
                    goto INSN_1822681BF
                endif

		        INSN_182268134:
		        UnityEngine.GameObject gameObject = new UnityEngine.GameObject()

		        gameObject..ctor("Volume") //(String name)
		        ulong local39 = 0

		        UnityEngine.Transform transform = gameObject.transform

		        transform.parent = local39

		        UnityEngine.Rendering.Volume volume = gameObject.AddComponent<UnityEngine.Rendering.Volume>()
		        volume.isGlobal = True
		        volume.priority = 10

		        gameObject.Add(volume) //(T item)

		        INSN_1822681BF:
		        System.Boolean isGlobal = volume.isGlobal
		        System.Int64 local44 = 32

		        while (local35 < )
		            ulong local45 = 0

		            System.ThrowHelper.ThrowArgumentOutOfRangeException()
		            ulong local47 = 0

		            System.ThrowHelper.ThrowArgumentOutOfRangeException()
		            local47.m_value = current2
		            gameObject. = local28
		            System.Int64 local50 = 1

		            gameObject.enabled = local50
		            local35 += 1
		            local44 += 16
		            local44 += 8
		        endwhile
                
		          = gameObject.

		        while (local35 < )
		            ulong local51 = 0

		            System.ThrowHelper.ThrowArgumentOutOfRangeException()
		            System.IntPtr m_CachedPtr = gameObject.m_CachedPtr
		            ulong local54 = 0

		            local51.enabled = local54
		            local35 += 1
		            local44 += 8
		        endwhile
                

		        local51.Clear()

		        local51.AddRange()

		        local51.Clear()
		        return
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()

		        INSN_182268398:

		        INSN_1822683BB:



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.FullscreenEffectSystem
	System.Int32 SortEntriesByImportance(ProjectM.Sequencer.FullscreenEffectSystem/Entry a, ProjectM.Sequencer.FullscreenEffectSystem/Entry b)

		System.Int32 int32 = .CompareTo()

		if (int32 == 0)
		    System.Single startTime = a.StartTime

		    System.Int32 int322 = .CompareTo(startTime) //(Single value)
		endif
        
		return int32



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.FullscreenEffectSystem
	System.Boolean EntryExistsThisFrame(ProjectM.Sequencer.FullscreenEffectSystem/Entry& entry)
		System.Collections.Generic.List`1<ProjectM.Sequencer.FullscreenEffectSystem/Entry> _Entries = this._Entries
		ulong local3 = 0

		while (local3 < )
		    ulong local4 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		    T[] _items = _Entries._items
		    T t = _items[local3]

		    System.Boolean boolean = UnityEngine.Object.op_Equality()

		    if (boolean != False)

		        if (boolean == False)
                    goto INSN_1822677BE
                endif
		    endif
            
		    System.Collections.Generic.List`1<ProjectM.Sequencer.FullscreenEffectSystem/Entry> _Entries2 = this._Entries
		    local3 += 1
		    local3 += 32
		endwhile
        
		goto INSN_1822677DD
        
		System.Int64 local10 = 1
		return local10

		INSN_1822677DD:
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.FullscreenEffectSystem
	System.Void .ctor()

		this.OnCreateForCompiler()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.FullscreenEffectSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		return


