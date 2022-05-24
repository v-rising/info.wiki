Type: MaterialChangeSystem_Hybrid


	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.MaterialChangeSystem_Hybrid
	System.Void OnCreate()

		Unity.Entities.World world = base.World

		ProjectM.Hybrid.HybridModelSystem orCreateSystem = world.GetOrCreateSystem<ProjectM.Hybrid.HybridModelSystem>()
		this._HybridModelSystem = orCreateSystem
		System.Collections.Generic.List`1<ProjectM.Sequencer.MaterialChangeSystem_Hybrid/GameObjectMaterialChange> list = new System.Collections.Generic.List`1<ProjectM.Sequencer.MaterialChangeSystem_Hybrid/GameObjectMaterialChange>()

		list..ctor()
		this._GameObjectMaterialChanges = list
		System.Collections.Generic.Dictionary`2<System.Int32,ProjectM.Sequencer.MaterialChangeSystem_Hybrid/RendererForThisFrame> dictionary = new System.Collections.Generic.Dictionary`2<System.Int32,ProjectM.Sequencer.MaterialChangeSystem_Hybrid/RendererForThisFrame>()

		dictionary..ctor()
		this._ThisFrameRenderers = dictionary
		System.Collections.Generic.List`1<ProjectM.Sequencer.MaterialChangeSystem_Hybrid/RendererInstanceId> list2 = new System.Collections.Generic.List`1<ProjectM.Sequencer.MaterialChangeSystem_Hybrid/RendererInstanceId>()

		list2..ctor()
		this._RendererUsedLastFrame = list2
		System.Collections.Generic.List`1<UnityEngine.Renderer> list3 = new System.Collections.Generic.List`1<UnityEngine.Renderer>()

		list3..ctor()
		this._CachedRenderers = list3
		System.Collections.Generic.Dictionary`2<System.Int32,ProjectM.Sequencer.MaterialChangeSystem_Hybrid/ReplacedMaterial> dictionary2 = new System.Collections.Generic.Dictionary`2<System.Int32,ProjectM.Sequencer.MaterialChangeSystem_Hybrid/ReplacedMaterial>()

		dictionary2..ctor()
		this._ReplacedMaterialsForRenderer = dictionary2
		ProjectM.Sequencer.MaterialPool materialPool = new ProjectM.Sequencer.MaterialPool()

		materialPool..ctor()
		this._MaterialPool = materialPool
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.MaterialChangeSystem_Hybrid
	System.Void AddMaterialChange(Unity.Entities.Entity entity, UnityEngine.Material material, System.Int32 rendererMask, System.Int32 importance, System.Boolean copyNormalMap, System.Boolean copyBaseMap, UnityEngine.Rendering.ShadowCastingMode shadowCastingMode)

		Unity.Entities.EntityManager entityManager = base.EntityManager

		System.Boolean boolean = this.Exists(entity) //(Entity entity)

		Unity.Assertions.Assert.IsTrue(boolean) //(Boolean condition)

		Unity.Entities.EntityManager entityManager2 = base.EntityManager

		System.Boolean boolean2 = this.HasComponent<ProjectM.Hybrid.HybridModelUser>(entity) //(Entity entity)

		if (boolean2 == False)

		    Unity.Entities.EntityManager entityManager3 = base.EntityManager

		    System.Boolean boolean3 = this.HasComponent<ProjectM.ParticleSettings>(entity) //(Entity entity)

		    if (boolean3 == False)
                goto INSN_184C2AAD2
            endif

		    Unity.Entities.EntityManager entityManager4 = base.EntityManager

		    ProjectM.ParticleSettings componentObject = this.GetComponentObject<ProjectM.ParticleSettings>(entity) //(Entity entity)

		    UnityEngine.GameObject gameObject = componentObject.gameObject
		else
		    ProjectM.Hybrid.HybridModelSystem _HybridModelSystem = this._HybridModelSystem
		    System.Collections.Generic.Dictionary`2<Unity.Entities.Entity,UnityEngine.GameObject> _EntityToGameObject = _HybridModelSystem._EntityToGameObject

		    UnityEngine.GameObject item = _EntityToGameObject.Item
		endif
        

		INSN_184C2AAD2:
		ulong local30 = 0

		System.Boolean boolean4 = UnityEngine.Object.op_Inequality(item, local30) //(Object x, Object y)

		if (boolean4 == False)
            goto INSN_184C2ABA0
        endif

		System.Boolean boolean5 = item.TryGetComponent<ProjectM.Hybrid.HybridModelRendererComponent>(local30) //(T& component)

		if (boolean5 == False)
            goto INSN_184C2ABA0
        endif
		System.Collections.Generic.List`1<ProjectM.Sequencer.MaterialChangeSystem_Hybrid/GameObjectMaterialChange> _GameObjectMaterialChanges = this._GameObjectMaterialChanges

		_GameObjectMaterialChanges.Add()

		INSN_184C2ABA0:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.MaterialChangeSystem_Hybrid
	System.Void OnUpdate()
		ulong local2 = 0
		ulong local3 = 0
		System.Collections.Generic.List`1<ProjectM.Sequencer.MaterialChangeSystem_Hybrid/GameObjectMaterialChange> _GameObjectMaterialChanges = this._GameObjectMaterialChanges

		_GameObjectMaterialChanges.Sort()
		System.Collections.Generic.Dictionary`2<System.Int32,ProjectM.Sequencer.MaterialChangeSystem_Hybrid/RendererForThisFrame> _ThisFrameRenderers = this._ThisFrameRenderers

		_ThisFrameRenderers.Clear()
		System.Collections.Generic.List`1<ProjectM.Sequencer.MaterialChangeSystem_Hybrid/GameObjectMaterialChange> _GameObjectMaterialChanges2 = this._GameObjectMaterialChanges
		System.Int32 _size = _GameObjectMaterialChanges2._size

		if (local3 < _size)
		    ulong local8 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		    T[] _items = _GameObjectMaterialChanges2._items
		    local3 += 1
		     local10 = _items[local3]
		     local11 = _items[local3]
		    System.Collections.Generic.List`1<UnityEngine.Renderer> _CachedRenderers = this._CachedRenderers

		    _CachedRenderers.Clear()

		    local10.GetRenderersWithMask()
		    System.Collections.Generic.List`1<UnityEngine.Renderer> _CachedRenderers2 = this._CachedRenderers

		    System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		    System.Boolean boolean = .MoveNext()

		    if (boolean != False)

		        System.Int32 instanceID = local2.GetInstanceID()
		        System.Collections.Generic.Dictionary`2<System.Int32,ProjectM.Sequencer.MaterialChangeSystem_Hybrid/RendererForThisFrame> _ThisFrameRenderers2 = this._ThisFrameRenderers
		        throw new System.NullReferenceException()

		        if (local22 == 0)
		            System.Collections.Generic.Dictionary`2<System.Int32,ProjectM.Sequencer.MaterialChangeSystem_Hybrid/RendererForThisFrame> _ThisFrameRenderers3 = this._ThisFrameRenderers

		            _ThisFrameRenderers3.Add(instanceID, local2) //(TKey key, TValue value)
		        endif
                
		        local3 += 1

		        .Dispose()

		        if (constant58 != 0)
                    goto INSN_184C2B7BB
                endif

		        if (local3 == 0)
                    goto INSN_184C2B24D
                endif
		        System.Int32 -1 = 4294967295

		        INSN_184C2B24D:
		        local3 += 1
		    endif
            
		    System.Collections.Generic.List`1<ProjectM.Sequencer.MaterialChangeSystem_Hybrid/RendererInstanceId> _RendererUsedLastFrame = this._RendererUsedLastFrame

		    System.Collections.Generic.List`1/Enumerator<T> enumerator2 = .GetEnumerator()

		    System.Boolean boolean2 = .MoveNext()

		    if (boolean2 == False)
                goto INSN_184C2B2DD
            endif
		    System.Collections.Generic.Dictionary`2<System.Int32,ProjectM.Sequencer.MaterialChangeSystem_Hybrid/RendererForThisFrame> _ThisFrameRenderers4 = this._ThisFrameRenderers
		    throw new System.NullReferenceException()

		    if (local33 != 0)
                goto INSN_184C2B290
            endif

		    this.RestoreMaterialsForRenderer(local2) //(Int32 instanceId)

		    INSN_184C2B2DD:
		    local3 += 1

		    .Dispose()

		    if (local3 != 0)
                goto INSN_184C2B7E4
            endif

		    if (local3 == 0)
                goto INSN_184C2B354
            endif
		    System.Int32 -1 = 4294967295

		    INSN_184C2B354:

		    .Clear()

		    System.Collections.Generic.Dictionary`2/KeyCollection<TKey,TValue> keys = .Keys

		    System.Collections.Generic.Dictionary`2/KeyCollection/Enumerator<TKey,TValue> enumerator3 = .GetEnumerator()

		    System.Boolean boolean3 = .MoveNext()

		    if (boolean3 == False)
                goto INSN_184C2B734
            endif

		    TValue item = .Item
		    ulong local44 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		      = local2.

		    System.Int32 instanceID2 = local42.GetInstanceID()

		    local42.Add(instanceID2) //(T item)

		    System.Boolean boolean4 = local42.TryGetValue(instanceID2, local2) //(TKey key, TValue& value)

		    if (boolean4 == False)
                goto INSN_184C2B50E
            endif

		    System.Boolean boolean5 = UnityEngine.Object.op_Equality()

		    if (boolean5 != False)
                goto INSN_184C2B3C0
            endif

		    .RestoreMaterialsForRenderer(instanceID2) //(Int32 instanceId)

		    INSN_184C2B50E:

		    if (constant114 == 0)
                goto INSN_184C2B52D
            endif

		    INSN_184C2B52D:
		    System.Boolean local52 = constant114 != 0

		    if (constant114 == 0)
                goto INSN_184C2B623
            endif

		    UnityEngine.Material originalMaterialForRenderer = local45.GetOriginalMaterialForRenderer()
		    ulong local56 = 0

		    System.Boolean boolean6 = UnityEngine.Object.op_Equality(originalMaterialForRenderer, local56) //(Object x, Object y)

		    if (boolean6 != False)
                goto INSN_184C2B6E8
            endif

		    UnityEngine.Material materialCopy = originalMaterialForRenderer.GetMaterialCopy()

		    if (constant114 == 0)
                goto INSN_184C2B5E7
            endif

		    ProjectM.Sequencer.MaterialPool.CopyNormalMap(originalMaterialForRenderer, materialCopy) //(Material source, Material destination)

		    INSN_184C2B5E7:

		    if (constant114 == 0)
                goto INSN_184C2B61E
            endif

		    ProjectM.Sequencer.MaterialPool.CopyBaseMap(originalMaterialForRenderer, materialCopy) //(Material source, Material destination)

		    INSN_184C2B61E:

		    INSN_184C2B623:

		    [instruction error - managed method being called is null]

		    local42.set_shadowCastingMode()

		    .Add()

		    INSN_184C2B6E8:

		    System.String name = local42.name

		    System.String string = System.String.Concat("GetOriginalMaterialForRenderer returned null for renderer: ", name) //(String str0, String str1)

		    UnityEngine.Debug.LogError(string) //(Object message)

		    INSN_184C2B734:

		    .Dispose()

		    if (local36 != 0)
                goto INSN_184C2B818
            endif

		    .Clear()
		    return
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()

		    INSN_184C2B7BB:

		    INSN_184C2B7E4:
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()

		    INSN_184C2B818:



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.MaterialChangeSystem_Hybrid
	System.Void RestoreMaterialsForRenderer(System.Int32 instanceId)
		System.Collections.Generic.Dictionary`2<System.Int32,ProjectM.Sequencer.MaterialChangeSystem_Hybrid/ReplacedMaterial> _ReplacedMaterialsForRenderer = this._ReplacedMaterialsForRenderer
		ulong local3 = 0

		System.Boolean boolean = _ReplacedMaterialsForRenderer.TryGetValue(instanceId, local3) //(TKey key, TValue& value)

		if (boolean != False)
		    ulong local6 = 0

		    System.Boolean boolean2 = UnityEngine.Object.op_Inequality(local3, local6) //(Object x, Object y)

		    if (boolean2 != False)

		        local3.RestoreMaterial(local3) //(Renderer renderer)
		    endif
            

		    if ( == 0)
                goto INSN_184C2B978
            endif
		    ProjectM.Sequencer.MaterialPool _MaterialPool = this._MaterialPool
		    System.Collections.Generic.Stack`1<UnityEngine.Material> _MaterialPool2 = _MaterialPool._MaterialPool

		    _MaterialPool2.Push(local3) //(T item)

		    INSN_184C2B978:
		    System.Collections.Generic.Dictionary`2<System.Int32,ProjectM.Sequencer.MaterialChangeSystem_Hybrid/ReplacedMaterial> _ReplacedMaterialsForRenderer2 = this._ReplacedMaterialsForRenderer

		    System.Boolean boolean3 = _ReplacedMaterialsForRenderer2.Remove(instanceId) //(TKey key)
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.MaterialChangeSystem_Hybrid
	System.Void .ctor()

		this.OnCreateForCompiler()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.MaterialChangeSystem_Hybrid
	System.Void OnCreateForCompiler()

		base..ctor()
		return


