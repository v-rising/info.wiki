Type: MaterialPropertySystem_Hybrid


	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.MaterialPropertySystem_Hybrid
	System.Void OnCreate()
		System.Collections.Generic.List`1<ProjectM.Sequencer.MaterialPropertySystem_Hybrid/HybridRendererAndDataIndex> list = new System.Collections.Generic.List`1<ProjectM.Sequencer.MaterialPropertySystem_Hybrid/HybridRendererAndDataIndex>()

		list..ctor()
		this._HybridRendererAndDataIndex = list
		System.Collections.Generic.List`1<ProjectM.Sequencer.ChangeData> list2 = new System.Collections.Generic.List`1<ProjectM.Sequencer.ChangeData>()

		list2..ctor()
		this._ChangeData = list2

		Unity.Entities.World world = base.World

		ProjectM.Hybrid.HybridModelSystem orCreateSystem = world.GetOrCreateSystem<ProjectM.Hybrid.HybridModelSystem>()
		this._HybridModelSystem = orCreateSystem
		System.Collections.Generic.List`1<ProjectM.Hybrid.HybridModelRendererComponent> list3 = new System.Collections.Generic.List`1<ProjectM.Hybrid.HybridModelRendererComponent>()

		list3..ctor()
		this._UsedThisFrame = list3
		System.Collections.Generic.List`1<ProjectM.Hybrid.HybridModelRendererComponent> list4 = new System.Collections.Generic.List`1<ProjectM.Hybrid.HybridModelRendererComponent>()

		list4..ctor()
		this._UsedLastFrame = list4
		System.Collections.Generic.List`1<UnityEngine.Renderer> list5 = new System.Collections.Generic.List`1<UnityEngine.Renderer>()

		list5..ctor()
		this._Renderers = list5
		System.Collections.Generic.List`1<System.Int32> list6 = new System.Collections.Generic.List`1<System.Int32>()

		list6..ctor()
		this._Masks = list6
		System.Int64 local10 = 20
		UnityEngine.MaterialPropertyBlock[] local11 = new UnityEngine.MaterialPropertyBlock[20]
		this._CachedBlocks = local11
		ulong local12 = 0

		while (local12 < local11.Length)
		    UnityEngine.MaterialPropertyBlock materialPropertyBlock = new UnityEngine.MaterialPropertyBlock()

		    materialPropertyBlock..ctor()

		    if (materialPropertyBlock != 0)

		        if (materialPropertyBlock == 0)
                    goto INSN_182F02B03
                endif
		    endif
            
		    local12 += 4
		    materialPropertyBlock. = materialPropertyBlock
		    local12 += 1
		endwhile
        
		return
		throw new System.NullReferenceException()

		INSN_182F02B03:



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.MaterialPropertySystem_Hybrid
	System.Void AddChange(Unity.Entities.Entity entity, System.Int32 importance, ProjectM.Sequencer.ChangeData& change)
		ulong local5 = 0

		Unity.Entities.EntityManager entityManager = base.EntityManager

		System.Boolean boolean = this.Exists(entity) //(Entity entity)

		Unity.Assertions.Assert.IsTrue(boolean) //(Boolean condition)

		Unity.Entities.EntityManager entityManager2 = base.EntityManager

		System.Boolean boolean2 = this.HasComponent<ProjectM.Hybrid.HybridModelUser>(entity) //(Entity entity)

		if (boolean2 == False)

		    Unity.Entities.EntityManager entityManager3 = base.EntityManager

		    System.Boolean boolean3 = this.HasComponent<ProjectM.ParticleSettings>(entity) //(Entity entity)

		    if (boolean3 != False)

		        Unity.Entities.EntityManager entityManager4 = base.EntityManager

		        ProjectM.ParticleSettings componentObject = this.GetComponentObject<ProjectM.ParticleSettings>(entity) //(Entity entity)

		        UnityEngine.GameObject gameObject = componentObject.gameObject

		        ProjectM.Hybrid.HybridModelRendererComponent component = gameObject.GetComponent<ProjectM.Hybrid.HybridModelRendererComponent>()
		        ulong local24 = 0

		        System.Boolean boolean4 = UnityEngine.Object.op_Inequality(component, local24) //(Object x, Object y)

		        if (boolean4 != False)
		            System.Collections.Generic.List`1<ProjectM.Sequencer.MaterialPropertySystem_Hybrid/HybridRendererAndDataIndex> _HybridRendererAndDataIndex = this._HybridRendererAndDataIndex
		            System.Collections.Generic.List`1<ProjectM.Sequencer.ChangeData> _ChangeData = this._ChangeData

		            _HybridRendererAndDataIndex.Add()
		            System.Collections.Generic.List`1<ProjectM.Sequencer.ChangeData> _ChangeData2 = this._ChangeData
		              = change.

		            _ChangeData2.Add()
		        endif
                
		        return
		    endif
            
		    ProjectM.Hybrid.HybridModelSystem _HybridModelSystem = this._HybridModelSystem
		    System.Collections.Generic.Dictionary`2<Unity.Entities.Entity,UnityEngine.GameObject> _EntityToGameObject = _HybridModelSystem._EntityToGameObject

		    UnityEngine.GameObject item = _EntityToGameObject.Item

		    System.Boolean boolean5 = item.TryGetComponent<ProjectM.Hybrid.HybridModelRendererComponent>()

		    if (boolean5 != False)
		        System.Collections.Generic.List`1<ProjectM.Sequencer.MaterialPropertySystem_Hybrid/HybridRendererAndDataIndex> _HybridRendererAndDataIndex2 = this._HybridRendererAndDataIndex
		        System.Collections.Generic.List`1<ProjectM.Sequencer.ChangeData> _ChangeData3 = this._ChangeData
		        throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.MaterialPropertySystem_Hybrid
	System.Void OnUpdate()
		System.Int32 100 = 100
		ulong local3 = 0
		ulong local4 = 0
		System.Collections.Generic.List`1<ProjectM.Hybrid.HybridModelRendererComponent> _UsedThisFrame = this._UsedThisFrame

		_UsedThisFrame.Clear()
		System.Collections.Generic.List`1<ProjectM.Sequencer.MaterialPropertySystem_Hybrid/HybridRendererAndDataIndex> _HybridRendererAndDataIndex = this._HybridRendererAndDataIndex

		_HybridRendererAndDataIndex.Sort()
		System.Collections.Generic.List`1<ProjectM.Sequencer.MaterialPropertySystem_Hybrid/HybridRendererAndDataIndex> _HybridRendererAndDataIndex2 = this._HybridRendererAndDataIndex

		while (local4 < )
		    ulong local8 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		    System.Int32 2 = 2
		    System.Int64 local12 = 1
		    local4 += 1
		    local4 += 3
		    System.Collections.Generic.List`1<ProjectM.Sequencer.MaterialPropertySystem_Hybrid/HybridRendererAndDataIndex> _HybridRendererAndDataIndex3 = this._HybridRendererAndDataIndex
		    System.Int32 _size = _HybridRendererAndDataIndex3._size

		    if (_size > local4)
		        ulong local15 = 0

		        System.ThrowHelper.ThrowArgumentOutOfRangeException()

		        System.Boolean boolean = UnityEngine.Object.op_Equality()

		        if (boolean != False)
		            local4 += 1
		            local12 += 1
		            local4 += 16
		        endif
                
		        System.Collections.Generic.List`1<System.Int32> _Masks = this._Masks

		        _Masks.Clear()
		        System.Collections.Generic.List`1<System.Int32> _Masks2 = this._Masks

		        .GetAllMasks(_Masks2) //(List`1 masks)
		        System.Collections.Generic.List`1<UnityEngine.Renderer> _Renderers = this._Renderers

		        _Renderers.Clear()
		        System.Collections.Generic.List`1<UnityEngine.Renderer> _Renderers2 = this._Renderers

		        .GetAllRenderers(_Renderers2) //(List`1 renderers)
		        System.Collections.Generic.List`1<UnityEngine.Renderer> _Renderers3 = this._Renderers
		        UnityEngine.MaterialPropertyBlock[] _CachedBlocks = this._CachedBlocks
		        System.Int32 _size2 = _Renderers3._size

		        if (_size2 <= _CachedBlocks.Length)
                    goto INSN_182F02FFA
                endif
		        UnityEngine.MaterialPropertyBlock[] local28 = new UnityEngine.MaterialPropertyBlock[_size2]
		        this._CachedBlocks = local28
		        ulong local29 = 0
		        UnityEngine.MaterialPropertyBlock[] _CachedBlocks2 = this._CachedBlocks

		        if (local29 >= _CachedBlocks2.Length)
                    goto INSN_182F02F83
                endif
		        UnityEngine.MaterialPropertyBlock materialPropertyBlock = new UnityEngine.MaterialPropertyBlock()

		        materialPropertyBlock..ctor()
		        throw new System.IndexOutOfRangeException()
		        local29 += 1

		        INSN_182F02F83:

		        System.String name = .name
		        System.Collections.Generic.List`1<UnityEngine.Renderer> _Renderers4 = this._Renderers
		        System.Int32 _size3 = _Renderers4._size

		        System.String string = System.String.Format("{0} had more renderers({1}) than cached blocks in MaterialPropertySystem. Had to grow, this is too many renderers for one gameobject!", name, name) //(String format, Object arg0, Object arg1)

		        UnityEngine.Debug.LogWarning(string) //(Object message)

		        INSN_182F02FFA:
		        ulong local41 = 0
		        System.Collections.Generic.List`1<UnityEngine.Renderer> _Renderers5 = this._Renderers

		        if (local41 >= )
                    goto INSN_182F03044
                endif
		        UnityEngine.MaterialPropertyBlock[] _CachedBlocks3 = this._CachedBlocks
		        UnityEngine.MaterialPropertyBlock materialPropertyBlock2 = _CachedBlocks3[local41]

		        materialPropertyBlock2.Clear()
		        local41 += 1

		        INSN_182F03044:

		        if (local12 <= 0)
                    goto INSN_182F0352D
                endif
		        System.Collections.Generic.List`1<ProjectM.Sequencer.MaterialPropertySystem_Hybrid/HybridRendererAndDataIndex> _HybridRendererAndDataIndex4 = this._HybridRendererAndDataIndex
		        ulong local47 = 0

		        System.ThrowHelper.ThrowArgumentOutOfRangeException()
		        T[] _items = _HybridRendererAndDataIndex4._items
		        System.Collections.Generic.List`1<ProjectM.Sequencer.ChangeData> _ChangeData = this._ChangeData
		        T local51 = _items[0]
		        T local52 = _items[2]
		        T local53 = _items[4]
		        T local54 = _items[6]
		        T local55 = _items[8]

		        System.String string2 = .ToString()

		        System.Int32 int32 = UnityEngine.Shader.PropertyToID(string2) //(String name)
		        System.Collections.Generic.List`1<System.Int32> _Masks3 = this._Masks

		        if (local41 >= )
                    goto INSN_182F034F2
                endif

		        if ( == int32)
                    goto INSN_182F034EB
                endif

		        if ( != 0)
                    goto INSN_182F0343E
                endif

		        if (constant95 > 7)
                    goto INSN_182F03AA4
                endif
		        _Masks3 += constant97
		        UnityEngine.MaterialPropertyBlock[] _CachedBlocks4 = this._CachedBlocks
		        UnityEngine.MaterialPropertyBlock materialPropertyBlock3 = _CachedBlocks4[local41]

		        System.Int32 int322 = UnityEngine.Shader.PropertyToID("_BlinkColor") //(String name)

		        [instruction error - managed method being called is null]

		        materialPropertyBlock3.SetVector()
		        local41 += 1
		        UnityEngine.MaterialPropertyBlock[] _CachedBlocks5 = this._CachedBlocks
		        UnityEngine.MaterialPropertyBlock materialPropertyBlock4 = _CachedBlocks5[local41]

		        System.Int32 int323 = UnityEngine.Shader.PropertyToID("_AlphaMultiply") //(String name)
		        UnityEngine.MaterialPropertyBlock[] _CachedBlocks6 = this._CachedBlocks
		        UnityEngine.MaterialPropertyBlock materialPropertyBlock5 = _CachedBlocks6[local41]

		        System.Int32 int324 = UnityEngine.Shader.PropertyToID("_DitherAlpha") //(String name)
		        UnityEngine.MaterialPropertyBlock[] _CachedBlocks7 = this._CachedBlocks
		        UnityEngine.MaterialPropertyBlock materialPropertyBlock6 = _CachedBlocks7[local41]

		        System.Int32 int325 = UnityEngine.Shader.PropertyToID("_DissolveColor") //(String name)
		        int322 = int325

		        [instruction error - managed method being called is null]

		        materialPropertyBlock6.SetVector()
		        local41 += 1
		        UnityEngine.MaterialPropertyBlock[] _CachedBlocks8 = this._CachedBlocks
		        UnityEngine.MaterialPropertyBlock materialPropertyBlock7 = _CachedBlocks8[local41]

		        System.Int32 int326 = UnityEngine.Shader.PropertyToID("_DissolveHeightMultiplier") //(String name)
		        UnityEngine.MaterialPropertyBlock[] _CachedBlocks9 = this._CachedBlocks
		        UnityEngine.MaterialPropertyBlock materialPropertyBlock8 = _CachedBlocks9[local41]

		        System.Int32 int327 = UnityEngine.Shader.PropertyToID("_RustleForceVector") //(String name)
		        int322 = int327

		        [instruction error - managed method being called is null]

		        materialPropertyBlock8.SetVector()
		        local41 += 1
		        UnityEngine.MaterialPropertyBlock[] _CachedBlocks10 = this._CachedBlocks
		        UnityEngine.MaterialPropertyBlock materialPropertyBlock9 = _CachedBlocks10[local41]

		        System.Int32 int328 = UnityEngine.Shader.PropertyToID("_RustleAnimationTime") //(String name)
		        UnityEngine.MaterialPropertyBlock[] _CachedBlocks11 = this._CachedBlocks
		        UnityEngine.MaterialPropertyBlock materialPropertyBlock10 = _CachedBlocks11[local41]

		        System.Int32 int329 = UnityEngine.Shader.PropertyToID("_OverlappingAnimationTime") //(String name)

		        INSN_182F0343E:
		        UnityEngine.MaterialPropertyBlock[] _CachedBlocks12 = this._CachedBlocks

		        if ( == 0)
                    goto INSN_182F034B4
                endif
		        UnityEngine.MaterialPropertyBlock materialPropertyBlock11 = _CachedBlocks12[local41]

		        [instruction error - managed method being called is null]

		        materialPropertyBlock11.SetVector()
		        local41 += 1

		        INSN_182F034B4:

		        materialPropertyBlock11.SetFloat()

		        INSN_182F034EB:
		        local41 += 1

		        INSN_182F034F2:
		        local4 += 1
		        local41 += 1
		        local9 += 16
		        System.Int64 local108 = 0

		        INSN_182F0352D:
		        System.Collections.Generic.List`1<UnityEngine.Renderer> _Renderers6 = this._Renderers

		        if (local108 >= )
                    goto INSN_182F03681
                endif
		        ulong local111 = 0
		        local4 = local41

		        System.Boolean boolean2 = UnityEngine.Object.op_Equality(local41, local111) //(Object x, Object y)

		        if (boolean2 != False)
                    goto INSN_182F0362C
                endif
		        System.Collections.Generic.List`1<UnityEngine.Renderer> _Renderers7 = this._Renderers
		        UnityEngine.MaterialPropertyBlock[] _CachedBlocks13 = this._CachedBlocks
		        UnityEngine.MaterialPropertyBlock materialPropertyBlock12 = _CachedBlocks13[local108]

		        .AddOtherPropertiesToBlock()
		        System.Collections.Generic.List`1<UnityEngine.Renderer> _Renderers8 = this._Renderers
		        UnityEngine.MaterialPropertyBlock[] _CachedBlocks14 = this._CachedBlocks
		        UnityEngine.MaterialPropertyBlock materialPropertyBlock13 = _CachedBlocks14[local108]

		        [instruction error - managed method being called is null]
		        local108 += 1

		        INSN_182F0362C:

		        System.String name2 = .name

		        System.String string3 = System.String.Concat("Renderer in ", name2, " is null, we should have protected against this. Why did it happen?") //(String str0, String str1, String str2)

		        UnityEngine.Debug.LogError(string3) //(Object message)
		        local108 += 1

		        INSN_182F03681:
		        System.Collections.Generic.List`1<ProjectM.Hybrid.HybridModelRendererComponent> _UsedThisFrame2 = this._UsedThisFrame

		        _UsedThisFrame2.Add()
		        local4 += local12
		        System.Collections.Generic.List`1<ProjectM.Sequencer.MaterialPropertySystem_Hybrid/HybridRendererAndDataIndex> _HybridRendererAndDataIndex5 = this._HybridRendererAndDataIndex
		    endwhile
            
		    System.Collections.Generic.List`1<ProjectM.Hybrid.HybridModelRendererComponent> _UsedLastFrame = this._UsedLastFrame

		    System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		    System.Boolean boolean3 = .MoveNext()

		    if (boolean3 == False)
                goto INSN_182F038C6
            endif
		    ulong local133 = 0

		    System.Boolean boolean4 = UnityEngine.Object.op_Equality(local3, local133) //(Object x, Object y)

		    if (boolean4 != False)
                goto INSN_182F03710
            endif
		    System.Collections.Generic.List`1<ProjectM.Hybrid.HybridModelRendererComponent> _UsedThisFrame3 = this._UsedThisFrame

		    System.Boolean boolean5 = _UsedThisFrame3.Contains(local3) //(T item)

		    if (boolean5 != False)
                goto INSN_182F03710
            endif
		    UnityEngine.MaterialPropertyBlock[] _CachedBlocks15 = this._CachedBlocks
		    UnityEngine.MaterialPropertyBlock local138 = _CachedBlocks15[0]
		    System.Collections.Generic.List`1<UnityEngine.Renderer> _Renderers9 = this._Renderers

		    _Renderers9.Clear()
		    System.Collections.Generic.List`1<UnityEngine.Renderer> _Renderers10 = this._Renderers

		    local3.GetAllRenderers(_Renderers10) //(List`1 renderers)
		    ulong local142 = 0
		    System.Collections.Generic.List`1<UnityEngine.Renderer> _Renderers11 = this._Renderers

		    if (local142 >= )
                goto INSN_182F03710
            endif

		    System.Boolean boolean6 = UnityEngine.Object.op_Equality()

		    if (boolean6 != False)
                goto INSN_182F03871
            endif

		    local138.Clear()

		    local3.AddOtherPropertiesToBlock()

		    [instruction error - managed method being called is null]
		    local142 += 1

		    INSN_182F03871:

		    System.String name3 = local3.name

		    System.String string4 = System.String.Concat("Renderer in ", name3, " is null, we should have protected against this. Why did it happen?") //(String str0, String str1, String str2)

		    UnityEngine.Debug.LogError(string4) //(Object message)
		    local142 += 1

		    INSN_182F038C6:
		    ulong local155 = 0

		    .Dispose()

		    if (local156 != 0)
                goto INSN_182F03BE6
            endif

		    .Clear()

		    .AddRange()

		    .Clear()

		    .Clear()
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.MaterialPropertySystem_Hybrid
	System.Void .ctor()

		this.OnCreateForCompiler()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.MaterialPropertySystem_Hybrid
	System.Void OnCreateForCompiler()

		base..ctor()
		return


