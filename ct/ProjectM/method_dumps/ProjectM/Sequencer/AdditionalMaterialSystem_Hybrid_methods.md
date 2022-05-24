Type: AdditionalMaterialSystem_Hybrid


	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.AdditionalMaterialSystem_Hybrid
	System.Void OnCreate()

		Unity.Entities.World world = base.World

		ProjectM.Hybrid.HybridModelSystem existingSystem = world.GetExistingSystem<ProjectM.Hybrid.HybridModelSystem>()
		this._HybridModelSystem = existingSystem

		Unity.Entities.World world2 = base.World

		ProjectM.Sequencer.SequencerEntityAssociationSystem existingSystem2 = world2.GetExistingSystem<ProjectM.Sequencer.SequencerEntityAssociationSystem>()
		this._SequencerEntityAssociationSystem = existingSystem2
		System.Collections.Generic.List`1<ProjectM.Sequencer.AdditionalMaterialSystem_Hybrid/GameObjectMaterialChange> list = new System.Collections.Generic.List`1<ProjectM.Sequencer.AdditionalMaterialSystem_Hybrid/GameObjectMaterialChange>()

		list..ctor()
		this._AdditionalMaterialEntries = list
		System.Collections.Generic.List`1<ProjectM.Sequencer.AdditionalMaterialSystem_Hybrid/HybridRendererAndInstanceId> list2 = new System.Collections.Generic.List`1<ProjectM.Sequencer.AdditionalMaterialSystem_Hybrid/HybridRendererAndInstanceId>()

		list2..ctor()
		this._GameObjectsThisFrame = list2
		System.Collections.Generic.List`1<ProjectM.Sequencer.AdditionalMaterialSystem_Hybrid/HybridRendererAndInstanceId> list3 = new System.Collections.Generic.List`1<ProjectM.Sequencer.AdditionalMaterialSystem_Hybrid/HybridRendererAndInstanceId>()

		list3..ctor()
		this._GameObjectsLastFrame = list3
		System.Collections.Generic.Dictionary`2<ProjectM.Sequencer.AdditionalMaterialSystem_Hybrid/HybridRendererAndInstanceId,ProjectM.Sequencer.AdditionalMaterialSystem_Hybrid/GameObjectMaterialChange> dictionary = new System.Collections.Generic.Dictionary`2<ProjectM.Sequencer.AdditionalMaterialSystem_Hybrid/HybridRendererAndInstanceId,ProjectM.Sequencer.AdditionalMaterialSystem_Hybrid/GameObjectMaterialChange>()

		dictionary..ctor()
		this._LastFrameState = dictionary
		System.Collections.Generic.Dictionary`2<System.Int32,ProjectM.Sequencer.AdditionalMaterialSystem_Hybrid/ReplacedMaterial> dictionary2 = new System.Collections.Generic.Dictionary`2<System.Int32,ProjectM.Sequencer.AdditionalMaterialSystem_Hybrid/ReplacedMaterial>()

		dictionary2..ctor()
		this._ReplacedMaterialsForRenderer = dictionary2
		System.Collections.Generic.List`1<System.Int32> list4 = new System.Collections.Generic.List`1<System.Int32>()

		list4..ctor()
		this._HybridModelRendererVersionLastFrame = list4
		System.Collections.Generic.List`1<UnityEngine.Renderer> list5 = new System.Collections.Generic.List`1<UnityEngine.Renderer>()

		list5..ctor()
		this._Renderers = list5
		UnityEngine.Material[] local14 = new UnityEngine.Material[1]
		this._CachedMaterialSetter_1 = local14
		UnityEngine.Material[] local15 = new UnityEngine.Material[2]
		this._CachedMaterialSetter_2 = local15
		ProjectM.Sequencer.MaterialPool materialPool = new ProjectM.Sequencer.MaterialPool()

		materialPool..ctor()
		this._MaterialPool = materialPool
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.AdditionalMaterialSystem_Hybrid
	System.Void OnDestroy()
		ProjectM.Sequencer.MaterialPool _MaterialPool = this._MaterialPool

		_MaterialPool.Cleanup()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.AdditionalMaterialSystem_Hybrid
	System.Void AddAdditionalMaterial(Unity.Entities.Entity entity, UnityEngine.Material material, System.Int32 rendererMask, System.Int32 importance, System.Boolean copyNormalMap, System.Boolean copyBaseMap, Unity.Entities.Entity additionalFakeEntity)

		Unity.Entities.EntityManager entityManager = base.EntityManager

		System.Boolean boolean = this.Exists(entity) //(Entity entity)

		Unity.Assertions.Assert.IsTrue(boolean) //(Boolean condition)

		Unity.Entities.EntityManager entityManager2 = base.EntityManager

		System.Boolean boolean2 = this.HasComponent<ProjectM.Hybrid.HybridModelUser>(entity) //(Entity entity)

		if (boolean2 == False)

		    Unity.Entities.EntityManager entityManager3 = base.EntityManager

		    System.Boolean boolean3 = this.HasComponent<ProjectM.ParticleSettings>(entity) //(Entity entity)

		    if (boolean3 == False)
                goto INSN_1822F19CF
            endif

		    Unity.Entities.EntityManager entityManager4 = base.EntityManager

		    ProjectM.ParticleSettings componentObject = this.GetComponentObject<ProjectM.ParticleSettings>(entity) //(Entity entity)

		    UnityEngine.GameObject gameObject = componentObject.gameObject
		else
		    ProjectM.Hybrid.HybridModelSystem _HybridModelSystem = this._HybridModelSystem
		    System.Collections.Generic.Dictionary`2<Unity.Entities.Entity,UnityEngine.GameObject> _EntityToGameObject = _HybridModelSystem._EntityToGameObject

		    UnityEngine.GameObject item = _EntityToGameObject.Item
		endif
        

		INSN_1822F19CF:
		ulong local30 = 0

		System.Boolean boolean4 = UnityEngine.Object.op_Inequality(item, local30) //(Object x, Object y)

		if (boolean4 == False)
            goto INSN_1822F1AB7
        endif

		System.Boolean boolean5 = item.TryGetComponent<ProjectM.Hybrid.HybridModelRendererComponent>(local30) //(T& component)

		if (boolean5 == False)
            goto INSN_1822F1AB7
        endif
		System.Collections.Generic.List`1<ProjectM.Sequencer.AdditionalMaterialSystem_Hybrid/GameObjectMaterialChange> _AdditionalMaterialEntries = this._AdditionalMaterialEntries

		_AdditionalMaterialEntries.Add()

		INSN_1822F1AB7:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.AdditionalMaterialSystem_Hybrid
	System.Void OnUpdate()
		. = 18446744073709551614
		ulong local1 = 0
		ulong local2 = 0
		System.Collections.Generic.List`1<ProjectM.Sequencer.AdditionalMaterialSystem_Hybrid/HybridRendererAndInstanceId> _GameObjectsThisFrame = this._GameObjectsThisFrame

		_GameObjectsThisFrame.Clear()
		System.Collections.Generic.List`1<ProjectM.Sequencer.AdditionalMaterialSystem_Hybrid/GameObjectMaterialChange> _AdditionalMaterialEntries = this._AdditionalMaterialEntries

		_AdditionalMaterialEntries.Sort()
		System.Collections.Generic.List`1<ProjectM.Sequencer.AdditionalMaterialSystem_Hybrid/GameObjectMaterialChange> _AdditionalMaterialEntries2 = this._AdditionalMaterialEntries
		System.Int32 _size = _AdditionalMaterialEntries2._size

		if (local2 < _size)
		    ulong local7 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		    T[] _items = _AdditionalMaterialEntries2._items
		    System.Int32 0 = 0
		     += 0
		    T t = _items[]
		    T t2 = _items[]

		    System.Int32 instanceID = t2.GetInstanceID()

		    System.Boolean boolean = UnityEngine.Object.op_Inequality()

		    if (boolean != False)
		        System.Collections.Generic.List`1<ProjectM.Sequencer.AdditionalMaterialSystem_Hybrid/HybridRendererAndInstanceId> _GameObjectsLastFrame = this._GameObjectsLastFrame

		        System.Int32 int32 = _GameObjectsLastFrame.IndexOf()
		        System.Boolean local19 = int32 == -1

		        if (int32 != -1)
		            System.Collections.Generic.List`1<System.Int32> _HybridModelRendererVersionLastFrame = this._HybridModelRendererVersionLastFrame

		            if (int32 < )

		                this.RestoreMaterialsForHybridModelRendererComponent()
		            endif
                    
		            System.Collections.Generic.Dictionary`2<ProjectM.Sequencer.AdditionalMaterialSystem_Hybrid/HybridRendererAndInstanceId,ProjectM.Sequencer.AdditionalMaterialSystem_Hybrid/GameObjectMaterialChange> _LastFrameState = this._LastFrameState

		            System.Boolean boolean2 = _LastFrameState.TryGetValue()

		            if (boolean2 == False)
                        goto INSN_1822F235A
                    endif

		            System.Boolean boolean3 = .Equals()

		            if (boolean3 != False)
                        goto INSN_1822F235A
                    endif
		            ulong local27 = 0

		            this.RestoreMaterialsForHybridModelRendererComponent()
		            System.Int64 local28 = 1

		            INSN_1822F235A:
		            System.Collections.Generic.List`1<UnityEngine.Renderer> _Renderers = this._Renderers

		            _Renderers.Clear()
		            System.Collections.Generic.List`1<UnityEngine.Renderer> _Renderers2 = this._Renderers

		            t2.GetRenderersWithMask(_Renderers2, local27) //(List`1 renderers, Int32 rendererTagMask)
		            System.Collections.Generic.List`1<UnityEngine.Renderer> _Renderers3 = this._Renderers
		            System.Int32 _size2 = _Renderers3._size
		            System.Collections.Generic.List`1<UnityEngine.Renderer> _Renderers4 = this._Renderers

		            System.Type type = _Renderers3.GetType()

		            System.Type typeFromHandle = System.Type.GetTypeFromHandle({'MeshRenderer' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		            System.Boolean boolean4 = System.Type.op_Inequality(type, typeFromHandle) //(Type left, Type right)

		            if (boolean4 == False)
                        goto INSN_1822F2398
                    endif

		            System.Type typeFromHandle2 = System.Type.GetTypeFromHandle({'SkinnedMeshRenderer' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		            System.Boolean boolean5 = System.Type.op_Inequality(type, typeFromHandle2) //(Type left, Type right)

		            if (boolean5 == False)
                        goto INSN_1822F2398
                    endif
		            System.Collections.Generic.List`1<UnityEngine.Renderer> _Renderers5 = this._Renderers

		            _Renderers5.RemoveAt(_size2) //(Int32 index)

		            if (local28 == 0)
                        goto INSN_1822F280D
                    endif
		            System.Collections.Generic.List`1<UnityEngine.Renderer> _Renderers6 = this._Renderers

		            System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		            System.Boolean boolean6 = .MoveNext()

		            if (boolean6 == False)
                        goto INSN_1822F26F7
                    endif
		            System.Collections.Generic.Dictionary`2<System.Int32,ProjectM.Sequencer.AdditionalMaterialSystem_Hybrid/ReplacedMaterial> _ReplacedMaterialsForRenderer = this._ReplacedMaterialsForRenderer

		            System.Int32 instanceID2 = local1.GetInstanceID()
		            throw new System.NullReferenceException()

		            if (local53 != 0)
                        goto INSN_1822F24C0
                    endif

		            if (constant100 == 0)
                        goto INSN_1822F251F
                    endif

		            INSN_1822F251F:
		            System.Boolean local55 = constant100 != 0

		            if (constant100 == 0)
                        goto INSN_1822F261C
                    endif

		            UnityEngine.Material originalMaterialForRenderer = t2.GetOriginalMaterialForRenderer(local1) //(Renderer renderer)
		            ulong local59 = 0

		            System.Boolean boolean7 = UnityEngine.Object.op_Equality(originalMaterialForRenderer, local59) //(Object x, Object y)

		            if (boolean7 != False)
                        goto INSN_1822F26AB
                    endif
		            ProjectM.Sequencer.MaterialPool _MaterialPool = this._MaterialPool

		            UnityEngine.Material materialCopy = _MaterialPool.GetMaterialCopy()

		            if (constant100 == 0)
                        goto INSN_1822F25E5
                    endif

		            ProjectM.Sequencer.MaterialPool.CopyNormalMap(originalMaterialForRenderer, materialCopy) //(Material source, Material destination)

		            INSN_1822F25E5:

		            if (constant100 == 0)
                        goto INSN_1822F261C
                    endif

		            ProjectM.Sequencer.MaterialPool.CopyBaseMap(originalMaterialForRenderer, materialCopy) //(Material source, Material destination)

		            INSN_1822F261C:
		            System.Collections.Generic.Dictionary`2<System.Int32,ProjectM.Sequencer.AdditionalMaterialSystem_Hybrid/ReplacedMaterial> _ReplacedMaterialsForRenderer2 = this._ReplacedMaterialsForRenderer

		            System.Int32 instanceID3 = local1.GetInstanceID()

		            _ReplacedMaterialsForRenderer2.Add(instanceID3, local1) //(TKey key, TValue value)

		            INSN_1822F26AB:

		            System.String name = local1.name

		            System.String string = System.String.Concat("GetOriginalMaterialForRenderer returned null for renderer: ", name) //(String str0, String str1)

		            UnityEngine.Debug.LogError(string) //(Object message)

		            INSN_1822F26F7:
		            local2 += 1

		            .Dispose()

		            if (local2 != 0)
                        goto INSN_1822F2D8D
                    endif

		            if (local2 == 0)
                        goto INSN_1822F27B8
                    endif
		            System.Int32 -1 = 4294967295

		            INSN_1822F27B8:

		            .Add()

		            INSN_1822F280D:
		             += 24

		            System.Boolean boolean8 = .ContainsKey()

		            if (boolean8 != False)
                        goto INSN_1822F285C
                    endif
		             += 24

		            .Add()

		            INSN_1822F285C:

		            System.Collections.Generic.List`1/Enumerator<T> enumerator2 = .GetEnumerator()

		            System.Boolean boolean9 = .MoveNext()

		            if (boolean9 == False)
                        goto INSN_1822F297D
                    endif

		            System.Int32 instanceID4 = local1.GetInstanceID()

		            System.Boolean boolean10 = .TryGetValue(instanceID4, local1) //(TKey key, TValue& value)

		            [instruction error - managed method being called is null]

		            [instruction error - managed method being called is null]

		            INSN_1822F297D:
		            local76 += 1

		            .Dispose()

		            if (local76 != 0)
                        goto INSN_1822F2DDE
                    endif

		            if (local76 == 0)
                        goto INSN_1822F2A12
                    endif
		            System.Int32 local89 = local76 - 1

		            INSN_1822F2A12:

		            .Add(t2) //(T item)
		        endif
                
		        local2 += 1
		    endif
            
		    System.Collections.Generic.List`1<ProjectM.Sequencer.AdditionalMaterialSystem_Hybrid/HybridRendererAndInstanceId> _GameObjectsLastFrame2 = this._GameObjectsLastFrame

		    System.Collections.Generic.List`1/Enumerator<T> enumerator3 = .GetEnumerator()
		    T current = enumerator3.current

		    System.Boolean boolean11 = .MoveNext()

		    if (boolean11 == False)
                goto INSN_1822F2B9A
            endif
		    System.Collections.Generic.List`1<ProjectM.Sequencer.AdditionalMaterialSystem_Hybrid/HybridRendererAndInstanceId> _GameObjectsThisFrame2 = this._GameObjectsThisFrame

		    System.Boolean boolean12 = _GameObjectsThisFrame2.Contains()

		    if (boolean12 != False)
                goto INSN_1822F2AE0
            endif
		    ProjectM.Sequencer.SequencerEntityAssociationSystem _SequencerEntityAssociationSystem = this._SequencerEntityAssociationSystem

		    _SequencerEntityAssociationSystem.RemoveEntity()

		    this.RestoreMaterialsForHybridModelRendererComponent()

		    INSN_1822F2B9A:
		    local2 += 1

		    .Dispose()

		    if (local2 != 0)
                goto INSN_1822F2E2A
            endif

		    if (local2 == 0)
                goto INSN_1822F2BF4
            endif
		    System.Int32 -1 = 4294967295

		    INSN_1822F2BF4:

		    .Clear()

		    .AddRange()

		    .Clear()

		    System.Collections.Generic.List`1/Enumerator<T> enumerator4 = .GetEnumerator()
		    T current2 = enumerator4.current

		    System.Boolean boolean13 = .MoveNext()

		    if (boolean13 == False)
                goto INSN_1822F2CD4
            endif
		      = .

		    .Add()

		    INSN_1822F2CD4:

		    .Dispose()

		    if (local2 != 0)
                goto INSN_1822F2E40
            endif

		    .Clear()
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.AdditionalMaterialSystem_Hybrid
	System.Void RestoreMaterialsForHybridModelRendererComponent(ProjectM.Sequencer.AdditionalMaterialSystem_Hybrid/HybridRendererAndInstanceId id)
		ulong local3 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality()

		if (boolean != False)
		    System.Collections.Generic.List`1<UnityEngine.Renderer> _Renderers = this._Renderers

		    _Renderers.Clear()
		    System.Collections.Generic.List`1<UnityEngine.Renderer> _Renderers2 = this._Renderers

		    .GetAllRenderers(_Renderers2) //(List`1 renderers)
		    System.Collections.Generic.List`1<UnityEngine.Renderer> _Renderers3 = this._Renderers

		    System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		    System.Boolean boolean2 = .MoveNext()

		    if (boolean2 != False)

		        System.Int32 instanceID = local3.GetInstanceID()

		        this.RestoreMaterialsForRenderer(instanceID) //(Int32 instanceId)
		    endif
            

		    .Dispose()

		    if (local19 != 0)
                goto INSN_1822F3088
            endif
		endif
        
		System.Collections.Generic.Dictionary`2<ProjectM.Sequencer.AdditionalMaterialSystem_Hybrid/HybridRendererAndInstanceId,ProjectM.Sequencer.AdditionalMaterialSystem_Hybrid/GameObjectMaterialChange> _LastFrameState = this._LastFrameState

		System.Boolean boolean3 = _LastFrameState.Remove()
		return
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_1822F3088:



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.AdditionalMaterialSystem_Hybrid
	System.Void RestoreMaterialsForRenderer(System.Int32 instanceId)
		System.Collections.Generic.Dictionary`2<System.Int32,ProjectM.Sequencer.AdditionalMaterialSystem_Hybrid/ReplacedMaterial> _ReplacedMaterialsForRenderer = this._ReplacedMaterialsForRenderer
		ulong local3 = 0

		System.Boolean boolean = _ReplacedMaterialsForRenderer.TryGetValue(instanceId, local3) //(TKey key, TValue& value)

		if (boolean != False)
		    ulong local6 = 0

		    System.Boolean boolean2 = UnityEngine.Object.op_Inequality(local3, local6) //(Object x, Object y)

		    if (boolean2 != False)
		        UnityEngine.Material[] _CachedMaterialSetter_1 = this._CachedMaterialSetter_1

		        [instruction error - managed method being called is null]
		          = boolean2.

		        if ( != 0)

		            if (boolean2 == False)
                        goto INSN_1822F3252
                    endif
		        endif
                
		        _CachedMaterialSetter_1[0] = 

		        [instruction error - managed method being called is null]
		    endif
            

		    if ( == 0)
                goto INSN_1822F3210
            endif
		    ProjectM.Sequencer.MaterialPool _MaterialPool = this._MaterialPool

		    _MaterialPool.ReturnMaterial(local3) //(Material material)

		    INSN_1822F3210:
		    System.Collections.Generic.Dictionary`2<System.Int32,ProjectM.Sequencer.AdditionalMaterialSystem_Hybrid/ReplacedMaterial> _ReplacedMaterialsForRenderer2 = this._ReplacedMaterialsForRenderer

		    System.Boolean boolean3 = _ReplacedMaterialsForRenderer2.Remove(instanceId) //(TKey key)
		endif
        
		return
		throw new System.NullReferenceException()

		INSN_1822F3252:



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.AdditionalMaterialSystem_Hybrid
	System.Void .ctor()

		this.OnCreateForCompiler()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.AdditionalMaterialSystem_Hybrid
	System.Void OnCreateForCompiler()

		base..ctor()
		return


