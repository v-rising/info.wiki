Type: AdditionalMaterialSystem_Dots


	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.AdditionalMaterialSystem_Dots
	System.Void OnCreate()

		Unity.Entities.EntityManager entityManager = base.EntityManager
		Unity.Entities.ComponentType[] local3 = new Unity.Entities.ComponentType[13]

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'LocalToWorld' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.op_Implicit(typeFromHandle) //(Type type)
		local3[0] = componentType

		System.Type typeFromHandle2 = System.Type.GetTypeFromHandle({'RenderMesh' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle2) //(Type type)
		local3[1] = componentType2

		System.Type typeFromHandle3 = System.Type.GetTypeFromHandle({'PerInstanceCullingTag' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle3) //(Type type)
		local3[2] = componentType3

		System.Type typeFromHandle4 = System.Type.GetTypeFromHandle({'RenderBounds' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle4) //(Type type)
		local3[3] = componentType4

		System.Type typeFromHandle5 = System.Type.GetTypeFromHandle({'WorldToLocal_Tag' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType5 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle5) //(Type type)
		local3[4] = componentType5

		System.Type typeFromHandle6 = System.Type.GetTypeFromHandle({'BuiltinMaterialPropertyUnity_MatrixPreviousM' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType6 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle6) //(Type type)
		local3[5] = componentType6

		System.Type typeFromHandle7 = System.Type.GetTypeFromHandle({'BuiltinMaterialPropertyUnity_MatrixPreviousMI_Tag' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType7 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle7) //(Type type)
		local3[6] = componentType7

		System.Type typeFromHandle8 = System.Type.GetTypeFromHandle({'BuiltinMaterialPropertyUnity_MotionVectorsParams' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType8 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle8) //(Type type)
		local3[7] = componentType8

		System.Type typeFromHandle9 = System.Type.GetTypeFromHandle({'BuiltinMaterialPropertyUnity_RenderingLayer' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType9 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle9) //(Type type)
		local3[8] = componentType9

		System.Type typeFromHandle10 = System.Type.GetTypeFromHandle({'BuiltinMaterialPropertyUnity_WorldTransformParams' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType10 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle10) //(Type type)
		local3[9] = componentType10

		System.Type typeFromHandle11 = System.Type.GetTypeFromHandle({'ShaderProperty_BlinkColor' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType11 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle11) //(Type type)
		local3[10] = componentType11

		System.Type typeFromHandle12 = System.Type.GetTypeFromHandle({'ShaderProperty_AlphaMultiply' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType12 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle12) //(Type type)
		local3[11] = componentType12

		System.Type typeFromHandle13 = System.Type.GetTypeFromHandle({'ShaderProperty_DitherAlpha' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType13 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle13) //(Type type)
		local3[12] = componentType13

		Unity.Entities.EntityArchetype entityArchetype = .CreateArchetype(local3) //(ComponentType[] types)
		this._Archetype = entityArchetype

		Unity.Entities.World world = base.World

		ProjectM.Sequencer.SequencerEntityAssociationSystem existingSystem = world.GetExistingSystem<ProjectM.Sequencer.SequencerEntityAssociationSystem>()
		this._SequencerEntityAssociationSystem = existingSystem
		System.Collections.Generic.List`1<ProjectM.Sequencer.AdditionalMaterialSystem_Dots/AdditionMaterialEntry> list = new System.Collections.Generic.List`1<ProjectM.Sequencer.AdditionalMaterialSystem_Dots/AdditionMaterialEntry>()

		list..ctor()
		this._AdditionMaterialEntries = list
		System.Collections.Generic.List`1<Unity.Entities.Entity> list2 = new System.Collections.Generic.List`1<Unity.Entities.Entity>()

		list2..ctor()
		this._EntitiesThisFrame = list2
		System.Collections.Generic.List`1<Unity.Entities.Entity> list3 = new System.Collections.Generic.List`1<Unity.Entities.Entity>()

		list3..ctor()
		this._EntitiesLastFrame = list3
		System.Collections.Generic.Dictionary`2<Unity.Entities.Entity,ProjectM.Sequencer.AdditionalMaterialSystem_Dots/AdditionalRenderer> dictionary = new System.Collections.Generic.Dictionary`2<Unity.Entities.Entity,ProjectM.Sequencer.AdditionalMaterialSystem_Dots/AdditionalRenderer>()

		dictionary..ctor()
		this._AdditionalRenderers = dictionary
		System.Collections.Generic.Dictionary`2<Unity.Entities.Entity,System.Collections.Generic.List`1<UnityEngine.Material>> dictionary2 = new System.Collections.Generic.Dictionary`2<Unity.Entities.Entity,System.Collections.Generic.List`1<UnityEngine.Material>>()

		dictionary2..ctor()
		this._CopiedMaterials = dictionary2
		ProjectM.Sequencer.MaterialPool materialPool = new ProjectM.Sequencer.MaterialPool()

		materialPool..ctor()
		this._MaterialPool = materialPool
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.AdditionalMaterialSystem_Dots
	System.Void OnDestroy()
		. = 18446744073709551614
		ulong local1 = 0
		ulong local2 = 0
		System.Collections.Generic.Dictionary`2<Unity.Entities.Entity,System.Collections.Generic.List`1<UnityEngine.Material>> _CopiedMaterials = this._CopiedMaterials

		System.Collections.Generic.Dictionary`2/ValueCollection<Unity.Entities.Entity,System.Collections.Generic.List`1<UnityEngine.Material>> values = _CopiedMaterials.Values

		System.Collections.Generic.Dictionary`2/ValueCollection/Enumerator<TKey,TValue> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		if (boolean != False)

		    System.Collections.Generic.List`1/Enumerator<T> enumerator2 = .GetEnumerator()

		    System.Boolean boolean2 = .MoveNext()

		    if (boolean2 != False)
		        ProjectM.Sequencer.MaterialPool _MaterialPool = this._MaterialPool

		        _MaterialPool.ReturnMaterial(local1) //(Material material)
		    endif
            
		    local2 += 1

		    .Dispose()

		    if (constant30 != 0)
                goto INSN_1822EF60E
            endif

		    if (local2 != 0)
		        System.Int32 -1 = 4294967295

		        if ( == 79)
		        endif
                

		        .Dispose()

		        if (constant38 != 0)
                    goto INSN_1822EF61E
                endif

		        .Cleanup()
		        return
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()

		        INSN_1822EF60E:
		        throw new System.NullReferenceException()

		        INSN_1822EF61E:



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.AdditionalMaterialSystem_Dots
	System.Void AddAdditionalMaterial(Unity.Entities.Entity entity, UnityEngine.Material material, System.Int32 importance, System.Boolean copyNormalMap, System.Boolean copyBaseMap, UnityEngine.Rendering.ShadowCastingMode shadowCastingMode, Unity.Entities.Entity additionalFakeEntity)

		Unity.Entities.EntityManager entityManager = base.EntityManager

		System.Boolean boolean = this.Exists(entity) //(Entity entity)

		Unity.Assertions.Assert.IsTrue(boolean) //(Boolean condition)

		Unity.Entities.EntityManager entityManager2 = base.EntityManager

		System.Boolean boolean2 = this.HasComponent<Unity.Entities.LinkedEntityGroup>(entity) //(Entity entity)

		if (boolean2 != False)
		    System.Collections.Generic.List`1<ProjectM.Sequencer.AdditionalMaterialSystem_Dots/AdditionMaterialEntry> _AdditionMaterialEntries = this._AdditionMaterialEntries

		    _AdditionMaterialEntries.Add()
		endif
        
		System.Collections.Generic.List`1<ProjectM.Sequencer.AdditionalMaterialSystem_Dots/AdditionMaterialEntry> _AdditionMaterialEntries2 = this._AdditionMaterialEntries

		_AdditionMaterialEntries2.Add()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.AdditionalMaterialSystem_Dots
	System.Void OnUpdate()
		. = 18446744073709551614
		ulong local1 = 0
		ulong local2 = 0
		ulong local3 = 0
		System.Collections.Generic.List`1<Unity.Entities.Entity> _EntitiesThisFrame = this._EntitiesThisFrame

		_EntitiesThisFrame.Clear()
		System.Collections.Generic.List`1<ProjectM.Sequencer.AdditionalMaterialSystem_Dots/AdditionMaterialEntry> _AdditionMaterialEntries = this._AdditionMaterialEntries

		_AdditionMaterialEntries.Sort()
		ulong local6 = 0
		System.Collections.Generic.List`1<ProjectM.Sequencer.AdditionalMaterialSystem_Dots/AdditionMaterialEntry> _AdditionMaterialEntries2 = this._AdditionMaterialEntries
		System.Int32 _size = _AdditionMaterialEntries2._size

		if (local6 < _size)
		    ulong local9 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		    T[] _items = _AdditionMaterialEntries2._items
		    System.Int32 0 = 0
		    T t = _items[]
		    T t2 = _items[]
		    ulong local13 = 0

		    [instruction error - managed method being called is null]

		    [instruction error - managed method being called is null]

		    if (local6 == 0)

		        [instruction error - managed method being called is null]
		        System.Collections.Generic.List`1<Unity.Entities.Entity> _EntitiesLastFrame = this._EntitiesLastFrame

		        System.Boolean boolean = _EntitiesLastFrame.Contains()
		        System.Boolean local18 = boolean == False

		        if (local6 != local18)
		            System.Collections.Generic.List`1<ProjectM.Sequencer.AdditionalMaterialSystem_Dots/CopiedEntity> list = new System.Collections.Generic.List`1<ProjectM.Sequencer.AdditionalMaterialSystem_Dots/CopiedEntity>()
		            System.Int64 local20 = 10

		            list..ctor(local20) //(Int32 capacity)

		            Unity.Entities.EntityManager entityManager = base.EntityManager

		            System.Boolean boolean2 = .Exists()

		            if (boolean2 != False)

		                Unity.Entities.EntityManager entityManager2 = base.EntityManager

		                Unity.Entities.Entity entity = .Instantiate()

		                Unity.Entities.EntityManager entityManager3 = base.EntityManager

		                Unity.Entities.DynamicBuffer`1<Unity.Entities.LinkedEntityGroup> buffer = .GetBuffer<Unity.Entities.LinkedEntityGroup>()

		                Unity.Collections.NativeArray`1<T> nativeArray = .ToNativeArray()

		                Unity.Entities.EntityManager entityManager4 = base.EntityManager

		                Unity.Entities.DynamicBuffer`1<Unity.Entities.LinkedEntityGroup> buffer2 = .GetBuffer<Unity.Entities.LinkedEntityGroup>()

		                Unity.Collections.NativeArray`1<T> nativeArray2 = .ToNativeArray()

		                if (nativeArray2 > 0)
		                    ulong local44 = 0

		                    Unity.Entities.EntityManager entityManager5 = base.EntityManager

		                    System.Boolean boolean3 = .HasComponent<Unity.Entities.Disabled>()

		                    if (boolean3 != False)
		                    else

		                        Unity.Entities.EntityManager entityManager6 = base.EntityManager

		                        System.Boolean boolean4 = .HasComponent<Unity.Rendering.DisableRendering>()
		                    endif
                            

		                    Unity.Entities.EntityManager entityManager7 = base.EntityManager

		                    System.Boolean boolean5 = .HasComponent<Unity.Rendering.RenderMesh>()

		                    if (boolean5 == False)
                                goto INSN_1822EFE5A
                            endif

		                    if ( != 0)
                                goto INSN_1822EFE5A
                            endif

		                    Unity.Entities.EntityManager entityManager8 = base.EntityManager

		                    .SetArchetype()

		                    list.Add()

		                    INSN_1822EFE5A:

		                    Unity.Entities.EntityManager entityManager9 = base.EntityManager

		                    System.Boolean boolean6 = .HasComponent<Unity.Entities.LinkedEntityGroup>()

		                    if (boolean6 == False)
                                goto INSN_1822EFEA4
                            endif

		                    Unity.Entities.EntityManager entityManager10 = base.EntityManager

		                    System.Boolean boolean7 = .RemoveComponent<Unity.Entities.LinkedEntityGroup>()

		                    INSN_1822EFEA4:

		                    Unity.Entities.EntityManager entityManager11 = base.EntityManager

		                    .DestroyEntity()
		                    local43 += 1
		                    local44 += 8
		                endif
                        
		                throw new System.MissingMethodException()
		                throw new System.MissingMethodException()
		            endif
                    

		            if (constant124 != 0)
                        goto INSN_1822F00F5
                    endif

		            if (constant124 != 0)
                        goto INSN_1822F00F5
                    endif

		            System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()
		            T current = enumerator.current

		            System.Boolean boolean8 = .MoveNext()

		            if (boolean8 == False)
                        goto INSN_1822F0059
                    endif

		            Unity.Entities.EntityManager entityManager12 = base.EntityManager

		            Unity.Rendering.RenderMesh sharedComponentData = .GetSharedComponentData<Unity.Rendering.RenderMesh>()
		            System.Int32 subMesh = sharedComponentData.subMesh

		            Unity.Entities.EntityManager entityManager13 = base.EntityManager

		            .SetSharedComponentData<Unity.Rendering.RenderMesh>()

		            INSN_1822F0059:
		            local3 += 1

		            .Dispose()

		            if (constant146 != 0)
                        goto INSN_1822F1588
                    endif

		            if (local3 == 0)
                        goto INSN_1822F03E3
                    endif
		            System.Int32 -1 = 4294967295

		            if ( != 860)
                        goto INSN_1822F03E3
                    endif

		            INSN_1822F00F5:
		            System.Int32 _size2 = list._size
		            System.Collections.Generic.List`1<UnityEngine.Material> list2 = new System.Collections.Generic.List`1<UnityEngine.Material>()

		            list2..ctor(_size2) //(Int32 capacity)

		            System.Collections.Generic.List`1/Enumerator<T> enumerator2 = .GetEnumerator()
		            T current2 = enumerator2.current

		            System.Boolean boolean9 = .MoveNext()

		            if (boolean9 == False)
                        goto INSN_1822F0328
                    endif

		            Unity.Entities.EntityManager entityManager14 = .EntityManager

		            Unity.Rendering.RenderMesh sharedComponentData2 = .GetSharedComponentData<Unity.Rendering.RenderMesh>()
		            System.Int32 subMesh2 = sharedComponentData2.subMesh

		            UnityEngine.Material materialCopy = .GetMaterialCopy()

		            if ( == 0)
                        goto INSN_1822F023B
                    endif

		            ProjectM.Sequencer.MaterialPool.CopyNormalMap(local1, materialCopy) //(Material source, Material destination)

		            INSN_1822F023B:

		            if (constant174 == 0)
                        goto INSN_1822F028F
                    endif

		            ProjectM.Sequencer.MaterialPool.CopyBaseMap(local1, materialCopy) //(Material source, Material destination)

		            INSN_1822F028F:

		            Unity.Entities.EntityManager entityManager15 = .EntityManager

		            .SetSharedComponentData<Unity.Rendering.RenderMesh>()

		            list2.Add(materialCopy) //(T item)

		            INSN_1822F0328:
		            local87 += 1

		            .Dispose()

		            if (list2 != 0)
                        goto INSN_1822F15A5
                    endif

		            if (local87 == 0)
                        goto INSN_1822F03C4
                    endif
		            System.Int32 local107 = local87 - 1

		            INSN_1822F03C4:
		            throw new System.NullReferenceException()

		            INSN_1822F03E3:
		            System.Int32 blinkColor = ProjectM.Sequencer.AdditionalMaterialSystem_Dots.BlinkColor

		            System.Boolean boolean10 = t.HasProperty(blinkColor) //(Int32 nameID)

		            if (boolean10 == False)
                        goto INSN_1822F05BC
                    endif
		            System.Int32 blinkColor2 = ProjectM.Sequencer.AdditionalMaterialSystem_Dots.BlinkColor

		            UnityEngine.Vector4 vector = .GetVector()

		            [instruction error - managed method being called is null]

		            System.Collections.Generic.List`1/Enumerator<T> enumerator3 = .GetEnumerator()
		            T current3 = enumerator3.current

		            System.Boolean boolean11 = .MoveNext()

		            if (boolean11 == False)
                        goto INSN_1822F052D
                    endif

		            Unity.Entities.EntityManager entityManager16 = .EntityManager

		            .SetComponentData<ProjectM.Presentation.ShaderProperty_BlinkColor>()

		            INSN_1822F052D:
		            local107 += 1

		            .Dispose()

		            if (list2 != 0)
                        goto INSN_1822F15B0
                    endif

		            if (local107 == 0)
                        goto INSN_1822F05BC
                    endif
		            System.Int32 local125 = local107 - 1
		            local107 = local125
		            if ( == 987) local107 = local125

		            INSN_1822F05BC:
		            System.Int32 alphaMultiply = ProjectM.Sequencer.AdditionalMaterialSystem_Dots.AlphaMultiply

		            System.Boolean boolean12 = t.HasProperty(alphaMultiply) //(Int32 nameID)

		            if (boolean12 == False)
                        goto INSN_1822F0760
                    endif
		            System.Int32 alphaMultiply2 = ProjectM.Sequencer.AdditionalMaterialSystem_Dots.AlphaMultiply

		            [instruction error - managed method being called is null]

		            System.Collections.Generic.List`1/Enumerator<T> enumerator4 = .GetEnumerator()
		            T current4 = enumerator4.current

		            System.Boolean boolean13 = .MoveNext()

		            if (boolean13 == False)
                        goto INSN_1822F06D1
                    endif

		            Unity.Entities.EntityManager entityManager17 = .EntityManager

		            .SetComponentData<ProjectM.Presentation.ShaderProperty_AlphaMultiply>()

		            INSN_1822F06D1:
		            local107 += 1

		            .Dispose()

		            if (list2 != 0)
                        goto INSN_1822F15C1
                    endif

		            if (local107 == 0)
                        goto INSN_1822F0760
                    endif
		            System.Int32 local138 = local107 - 1
		            local107 = local138
		            if ( == 0x455) local107 = local138

		            INSN_1822F0760:
		            System.Int32 ditherAlpha = ProjectM.Sequencer.AdditionalMaterialSystem_Dots.DitherAlpha

		            System.Boolean boolean14 = t.HasProperty(ditherAlpha) //(Int32 nameID)

		            if (boolean14 == False)
                        goto INSN_1822F0900
                    endif
		            System.Int32 ditherAlpha2 = ProjectM.Sequencer.AdditionalMaterialSystem_Dots.DitherAlpha

		            [instruction error - managed method being called is null]

		            System.Collections.Generic.List`1/Enumerator<T> enumerator5 = .GetEnumerator()
		            T current5 = enumerator5.current

		            System.Boolean boolean15 = .MoveNext()

		            if (boolean15 == False)
                        goto INSN_1822F0871
                    endif

		            Unity.Entities.EntityManager entityManager18 = .EntityManager

		            .SetComponentData<ProjectM.Presentation.ShaderProperty_DitherAlpha>()

		            INSN_1822F0871:
		            local107 += 1

		            .Dispose()

		            if (list2 != 0)
                        goto INSN_1822F15D2
                    endif

		            if (local107 == 0)
                        goto INSN_1822F0900
                    endif
		            System.Int32 local151 = local107 - 1
		            local107 = local151
		            if ( == 0x4CF) local107 = local151

		            INSN_1822F0900:
		            System.Int32 rustleForceVector = ProjectM.Sequencer.AdditionalMaterialSystem_Dots.RustleForceVector

		            System.Boolean boolean16 = t.HasProperty(rustleForceVector) //(Int32 nameID)

		            if (boolean16 == False)
                        goto INSN_1822F0ADC
                    endif
		            System.Int32 rustleForceVector2 = ProjectM.Sequencer.AdditionalMaterialSystem_Dots.RustleForceVector

		            UnityEngine.Vector4 vector2 = .GetVector()

		            [instruction error - managed method being called is null]



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.AdditionalMaterialSystem_Dots
	System.Void .ctor()

		this.OnCreateForCompiler()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.AdditionalMaterialSystem_Dots
	static System.Void .cctor()

		System.Int32 int32 = UnityEngine.Shader.PropertyToID("_BlinkColor") //(String name)
		ProjectM.Sequencer.AdditionalMaterialSystem_Dots.BlinkColor = int32

		System.Int32 int322 = UnityEngine.Shader.PropertyToID("_AlphaMultiply") //(String name)
		ProjectM.Sequencer.AdditionalMaterialSystem_Dots.AlphaMultiply = int322

		System.Int32 int323 = UnityEngine.Shader.PropertyToID("_DitherAlpha") //(String name)
		ProjectM.Sequencer.AdditionalMaterialSystem_Dots.DitherAlpha = int323

		System.Int32 int324 = UnityEngine.Shader.PropertyToID("_RustleForceVector") //(String name)
		ProjectM.Sequencer.AdditionalMaterialSystem_Dots.RustleForceVector = int324

		System.Int32 int325 = UnityEngine.Shader.PropertyToID("_RustleAnimationTime") //(String name)
		ProjectM.Sequencer.AdditionalMaterialSystem_Dots.RustleAnimationTime = int325

		System.Int32 int326 = UnityEngine.Shader.PropertyToID("_OverlappingAnimationTime") //(String name)
		ProjectM.Sequencer.AdditionalMaterialSystem_Dots.OverlappingAnimationTime = int326
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.AdditionalMaterialSystem_Dots
	System.Void OnCreateForCompiler()

		base..ctor()
		return


