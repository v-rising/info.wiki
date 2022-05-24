Type: MaterialChangeSystem_Dots


	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.MaterialChangeSystem_Dots
	System.Void OnCreate()
		System.Collections.Generic.List`1<ProjectM.Sequencer.MaterialChangeSystem_Dots/EntityMaterialChange> list = new System.Collections.Generic.List`1<ProjectM.Sequencer.MaterialChangeSystem_Dots/EntityMaterialChange>()

		list..ctor()
		this._EntityMaterialChanges = list
		System.Collections.Generic.Dictionary`2<Unity.Entities.Entity,System.Collections.Generic.List`1<ProjectM.Sequencer.MaterialChangeSystem_Dots/OriginalMaterial>> dictionary = new System.Collections.Generic.Dictionary`2<Unity.Entities.Entity,System.Collections.Generic.List`1<ProjectM.Sequencer.MaterialChangeSystem_Dots/OriginalMaterial>>()

		dictionary..ctor()
		this._Entity_OriginalMaterials = dictionary
		System.Collections.Generic.List`1<ProjectM.Sequencer.MaterialChangeSystem_Dots/EntityMaterialChange> list2 = new System.Collections.Generic.List`1<ProjectM.Sequencer.MaterialChangeSystem_Dots/EntityMaterialChange>()

		list2..ctor()
		this._LastFrameChanges = list2
		System.Collections.Generic.Dictionary`2<Unity.Entities.Entity,UnityEngine.Material> dictionary2 = new System.Collections.Generic.Dictionary`2<Unity.Entities.Entity,UnityEngine.Material>()

		dictionary2..ctor()
		this._CopiedMaterials = dictionary2
		ProjectM.Sequencer.MaterialPool materialPool = new ProjectM.Sequencer.MaterialPool()

		materialPool..ctor()
		this._MaterialPool = materialPool



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.MaterialChangeSystem_Dots
	System.Void OnDestroy()
		ulong local2 = 0
		System.Collections.Generic.Dictionary`2<Unity.Entities.Entity,UnityEngine.Material> _CopiedMaterials = this._CopiedMaterials

		System.Collections.Generic.Dictionary`2/ValueCollection<Unity.Entities.Entity,UnityEngine.Material> values = _CopiedMaterials.Values

		System.Collections.Generic.Dictionary`2/ValueCollection/Enumerator<TKey,TValue> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		if (boolean != False)
		    ProjectM.Sequencer.MaterialPool _MaterialPool = this._MaterialPool
		    System.Collections.Generic.Stack`1<UnityEngine.Material> _MaterialPool2 = _MaterialPool._MaterialPool

		    _MaterialPool2.Push(local2) //(T item)
		endif
        

		.Dispose()

		if (local11 != 0)
            goto INSN_184C29C45
        endif

		UnityEngine.Material material = .Pop()

		UnityEngine.Object.Destroy(material) //(Object obj)
		endwhile
    
		return
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_184C29C45:



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.MaterialChangeSystem_Dots
	System.Void AddMaterialChange(Unity.Entities.Entity entity, UnityEngine.Material material, System.Int32 rendererMask, System.Int32 importance, System.Boolean copyNormalMap, System.Boolean copyBaseMap, UnityEngine.Rendering.ShadowCastingMode shadowCastingMode)
		ulong local9 = 0

		Unity.Entities.EntityManager entityManager = base.EntityManager

		System.Boolean boolean = this.Exists(entity) //(Entity entity)

		Unity.Assertions.Assert.IsTrue(boolean) //(Boolean condition)

		Unity.Entities.EntityManager entityManager2 = base.EntityManager

		System.Boolean boolean2 = this.HasComponent<Unity.Entities.LinkedEntityGroup>(entity) //(Entity entity)

		if (boolean2 != False)
		    System.Collections.Generic.List`1<ProjectM.Sequencer.MaterialChangeSystem_Dots/EntityMaterialChange> _EntityMaterialChanges = this._EntityMaterialChanges

		    while (local9 < )
		        ulong local20 = 0

		        System.ThrowHelper.ThrowArgumentOutOfRangeException()
		        T[] _items = _EntityMaterialChanges._items
		        ulong local22 = 0
		        T t = _items[local9]

		        [instruction error - managed method being called is null]

		        if (_items == 0)
		            System.Collections.Generic.List`1<ProjectM.Sequencer.MaterialChangeSystem_Dots/EntityMaterialChange> _EntityMaterialChanges2 = this._EntityMaterialChanges
		            local9 += 1
		            local9 += 32
		        endwhile
                
		        goto INSN_184C29889
                
		        System.Collections.Generic.List`1<ProjectM.Sequencer.MaterialChangeSystem_Dots/EntityMaterialChange> _EntityMaterialChanges3 = this._EntityMaterialChanges

		        _EntityMaterialChanges3.set_Item(local9, local22) //(Int32 index, T value)
		    endif
            
		    return

		    INSN_184C29889:

		    rendererMask.Add(entity) //(T item)
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.MaterialChangeSystem_Dots
	System.Void OnUpdate()
		ulong local2 = 0
		ulong local3 = 0
		System.Collections.Generic.List`1<ProjectM.Sequencer.MaterialChangeSystem_Dots/EntityMaterialChange> _EntityMaterialChanges = this._EntityMaterialChanges

		while (local3 < )
		    ulong local5 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		    T[] _items = _EntityMaterialChanges._items
		    T t = _items[local3]
		    System.Collections.Generic.List`1<ProjectM.Sequencer.MaterialChangeSystem_Dots/EntityMaterialChange> _LastFrameChanges = this._LastFrameChanges

		    System.Int32 int32 = _LastFrameChanges.IndexOf()

		    if (int32 == -1)
		        System.Collections.Generic.List`1<ProjectM.Sequencer.MaterialChangeSystem_Dots/EntityMaterialChange> _LastFrameChanges2 = this._LastFrameChanges
		        System.Int32 _size = _LastFrameChanges2._size

		        if (local3 < _size)
		            ulong local12 = 0

		            System.ThrowHelper.ThrowArgumentOutOfRangeException()
		            T[] _items2 = _LastFrameChanges2._items
		            T t2 = _items2[local3]

		            [instruction error - managed method being called is null]

		            if (_items2 == 0)
		                local3 += 1
		                local3 += 32
		            endif
                    

		            this.RestoreMaterials()
		            System.Collections.Generic.List`1<ProjectM.Sequencer.MaterialChangeSystem_Dots/EntityMaterialChange> _LastFrameChanges3 = this._LastFrameChanges

		            _LastFrameChanges3.RemoveAt(local3) //(Int32 index)
		        endif
                
		        System.Collections.Generic.List`1<ProjectM.Sequencer.MaterialChangeSystem_Dots/OriginalMaterial> list = new System.Collections.Generic.List`1<ProjectM.Sequencer.MaterialChangeSystem_Dots/OriginalMaterial>()
		        System.Int64 local19 = 10

		        list..ctor(local19) //(Int32 capacity)

		        Unity.Entities.EntityManager entityManager = base.EntityManager

		        Unity.Entities.DynamicBuffer`1<Unity.Entities.LinkedEntityGroup> buffer = .GetBuffer<Unity.Entities.LinkedEntityGroup>()

		        System.Int32 length = .Length

		        if (length <= 0)
                    goto INSN_184C2A137
                endif

		        Unity.Entities.LinkedEntityGroup item = .Item

		        Unity.Entities.EntityManager entityManager2 = base.EntityManager

		        System.Boolean boolean = .HasComponent<Unity.Rendering.RenderMesh>()

		        if (boolean == False)
                    goto INSN_184C2A11A
                endif

		        Unity.Entities.EntityManager entityManager3 = base.EntityManager

		        Unity.Rendering.RenderMesh sharedComponentData = .GetSharedComponentData<Unity.Rendering.RenderMesh>()
		        System.Int32 subMesh = sharedComponentData.subMesh

		        list.Add()

		        INSN_184C2A11A:
		        local3 += 1

		        System.Int32 length2 = .Length

		        INSN_184C2A137:
		        System.Collections.Generic.Dictionary`2<Unity.Entities.Entity,System.Collections.Generic.List`1<ProjectM.Sequencer.MaterialChangeSystem_Dots/OriginalMaterial>> _Entity_OriginalMaterials = this._Entity_OriginalMaterials
		        throw new System.NullReferenceException()

		        Unity.Entities.EntityManager entityManager4 = base.EntityManager

		        Unity.Entities.DynamicBuffer`1<Unity.Entities.LinkedEntityGroup> buffer2 = .GetBuffer<Unity.Entities.LinkedEntityGroup>()

		        Unity.Collections.NativeArray`1<T> nativeArray = .ToNativeArray()

		        if (nativeArray <= 0)
                    goto INSN_184C2A3FA
                endif

		        Unity.Entities.EntityManager entityManager5 = base.EntityManager

		        System.Boolean boolean2 = .HasComponent<Unity.Rendering.RenderMesh>()

		        if (boolean2 == False)
                    goto INSN_184C2A3DD
                endif

		        Unity.Entities.EntityManager entityManager6 = base.EntityManager

		        Unity.Rendering.RenderMesh sharedComponentData2 = .GetSharedComponentData<Unity.Rendering.RenderMesh>()
		        System.Int32 subMesh2 = sharedComponentData2.subMesh

		        if (constant77 != 0)
                    goto INSN_184C2A27F
                endif

		        if (constant77 == 0)
                    goto INSN_184C2A375
                endif

		        INSN_184C2A27F:
		        System.Collections.Generic.Dictionary`2<Unity.Entities.Entity,UnityEngine.Material> _CopiedMaterials = this._CopiedMaterials
		        throw new System.NullReferenceException()

		        if (local53 != 0)
                    goto INSN_184C2A356
                endif
		        ProjectM.Sequencer.MaterialPool _MaterialPool = this._MaterialPool

		        UnityEngine.Material materialCopy = _MaterialPool.GetMaterialCopy()

		        if (constant77 == 0)
                    goto INSN_184C2A2F9
                endif
		        local3 = local2

		        ProjectM.Sequencer.MaterialPool.CopyNormalMap(local2, materialCopy) //(Material source, Material destination)

		        INSN_184C2A2F9:

		        if (constant77 == 0)
                    goto INSN_184C2A335
                endif
		        local3 = local2

		        ProjectM.Sequencer.MaterialPool.CopyBaseMap(local2, materialCopy) //(Material source, Material destination)

		        INSN_184C2A335:
		        System.Collections.Generic.Dictionary`2<Unity.Entities.Entity,UnityEngine.Material> _CopiedMaterials2 = this._CopiedMaterials
		        throw new System.NullReferenceException()

		        INSN_184C2A356:
		        System.Collections.Generic.Dictionary`2<Unity.Entities.Entity,UnityEngine.Material> _CopiedMaterials3 = this._CopiedMaterials

		        UnityEngine.Material item2 = _CopiedMaterials3.Item

		        INSN_184C2A375:

		        Unity.Entities.EntityManager entityManager7 = base.EntityManager

		        .SetSharedComponentData<Unity.Rendering.RenderMesh>()

		        INSN_184C2A3DD:
		        local3 += 1
		        local3 += 8

		        INSN_184C2A3FA:
		        throw new System.MissingMethodException()
		    else
		        System.Collections.Generic.List`1<ProjectM.Sequencer.MaterialChangeSystem_Dots/EntityMaterialChange> _LastFrameChanges4 = this._LastFrameChanges

		        _LastFrameChanges4.RemoveAt(int32) //(Int32 index)
		    endif
            
		    local3 += 1
		    local3 += 32
		    System.Collections.Generic.List`1<ProjectM.Sequencer.MaterialChangeSystem_Dots/EntityMaterialChange> _EntityMaterialChanges2 = this._EntityMaterialChanges
		endwhile
        
		System.Collections.Generic.List`1<ProjectM.Sequencer.MaterialChangeSystem_Dots/EntityMaterialChange> _LastFrameChanges5 = this._LastFrameChanges

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()
		T current = enumerator.current
		  = enumerator.

		System.Boolean boolean3 = .MoveNext()

		if (boolean3 == False)
            goto INSN_184C2A4CD
        endif

		this.RestoreMaterials(local2) //(Entity entity)

		INSN_184C2A4CD:

		.Dispose()

		if (local77 != 0)
            goto INSN_184C2A5BC
        endif

		.Clear()

		.AddRange()

		.Clear()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.MaterialChangeSystem_Dots
	System.Void RestoreMaterials(Unity.Entities.Entity entity)
		. = 18446744073709551614
		ulong local2 = 0
		ulong local3 = 0
		System.Collections.Generic.Dictionary`2<Unity.Entities.Entity,System.Collections.Generic.List`1<ProjectM.Sequencer.MaterialChangeSystem_Dots/OriginalMaterial>> _Entity_OriginalMaterials = this._Entity_OriginalMaterials

		System.Collections.Generic.List`1<ProjectM.Sequencer.MaterialChangeSystem_Dots/OriginalMaterial> item = _Entity_OriginalMaterials.Item

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()
		T current = enumerator.current

		System.Boolean boolean = .MoveNext()

		if (boolean != False)

		    Unity.Entities.EntityManager entityManager = base.EntityManager

		    System.Boolean boolean2 = .HasComponent<Unity.Rendering.RenderMesh>()

		    if (boolean2 != False)

		        Unity.Entities.EntityManager entityManager2 = base.EntityManager

		        Unity.Rendering.RenderMesh sharedComponentData = .GetSharedComponentData<Unity.Rendering.RenderMesh>()
		        System.Int32 subMesh = sharedComponentData.subMesh

		        Unity.Entities.EntityManager entityManager3 = base.EntityManager

		        .SetSharedComponentData<Unity.Rendering.RenderMesh>()
		    endif
            
		    System.Collections.Generic.Dictionary`2<Unity.Entities.Entity,UnityEngine.Material> _CopiedMaterials = this._CopiedMaterials

		    System.Boolean boolean3 = _CopiedMaterials.TryGetValue()

		    if (boolean3 != False)
		        ProjectM.Sequencer.MaterialPool _MaterialPool = this._MaterialPool

		        _MaterialPool.ReturnMaterial(local3) //(Material material)
		        System.Collections.Generic.Dictionary`2<Unity.Entities.Entity,UnityEngine.Material> _CopiedMaterials2 = this._CopiedMaterials

		        System.Boolean boolean4 = _CopiedMaterials2.Remove()
		    endif
            

		    .Dispose()

		    if (local28 != 0)
                goto INSN_184C2A932
            endif

		    System.Boolean boolean5 = .Remove()
		    return
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()

		    INSN_184C2A932:



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.MaterialChangeSystem_Dots
	System.Void .ctor()

		this.OnCreateForCompiler()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.MaterialChangeSystem_Dots
	System.Void OnCreateForCompiler()

		base..ctor()
		return


