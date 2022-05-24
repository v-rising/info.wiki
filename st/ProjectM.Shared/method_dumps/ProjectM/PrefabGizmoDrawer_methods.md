Type: PrefabGizmoDrawer


	Generated Pseudocode:

	Declaring Type: ProjectM.PrefabGizmoDrawer
	System.Boolean get_IsInPrefabIsolationMode()
		System.Boolean _IsInPrefabIsolationMode = this._IsInPrefabIsolationMode
		return _IsInPrefabIsolationMode



	Generated Pseudocode:

	Declaring Type: ProjectM.PrefabGizmoDrawer
	System.Boolean get_InPrefabPreviewForOtherTarget()
		System.Boolean _InPrefabPreviewForOtherTarget = this._InPrefabPreviewForOtherTarget
		return _InPrefabPreviewForOtherTarget



	Generated Pseudocode:

	Declaring Type: ProjectM.PrefabGizmoDrawer
	System.Boolean get_InPrefabStageForThisTarget()
		System.Boolean _InPrefabStageForThisTarget = this._InPrefabStageForThisTarget
		return _InPrefabStageForThisTarget



	Generated Pseudocode:

	Declaring Type: ProjectM.PrefabGizmoDrawer
	ProjectM.PrefabGuidComponent get_Prefab()
		ProjectM.PrefabGuidComponent _Prefab = this._Prefab
		return _Prefab



	Generated Pseudocode:

	Declaring Type: ProjectM.PrefabGizmoDrawer
	System.Void set_Prefab(ProjectM.PrefabGuidComponent value)
		ProjectM.PrefabGuidComponent _Prefab = this._Prefab

		System.Boolean boolean = UnityEngine.Object.op_Equality(_Prefab, value) //(Object x, Object y)

		if (boolean == False)
		    this._Prefab = value

		    this.ResetEntityPreview()
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.PrefabGizmoDrawer
	System.Void ResetEntityPreview()
		Unity.Entities.World _PreviewWorld = this._PreviewWorld

		if (_PreviewWorld != 0)

		    System.Boolean isCreated = _PreviewWorld.IsCreated

		    if (isCreated != False)
		        Unity.Entities.World _PreviewWorld2 = this._PreviewWorld

		        Unity.Entities.EntityManager entityManager = _PreviewWorld2.EntityManager
		        Unity.Entities.Entity _PreviewEntity = this._PreviewEntity

		        System.Boolean boolean = .Exists(_PreviewEntity) //(Entity entity)

		        if (boolean != False)
		            Unity.Entities.World _PreviewWorld3 = this._PreviewWorld

		            Unity.Entities.EntityManager entityManager2 = _PreviewWorld3.EntityManager
		            Unity.Entities.Entity _PreviewEntity2 = this._PreviewEntity

		            .DestroyEntity(_PreviewEntity2) //(Entity entity)
		        endif
                
		        ulong local16 = 0

		        [instruction error - managed method being called is null]
		        this._PreviewEntity = 
		        return
		        throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.PrefabGizmoDrawer
	System.Void Update_Step1_StageState(UnityEngine.Transform transform)



	Generated Pseudocode:

	Declaring Type: ProjectM.PrefabGizmoDrawer
	System.Void Update_Step2(UnityEngine.Transform transform)
		ulong local2 = 0
		ulong local4 = 0

		UnityEngine.Matrix4x4 localToWorldMatrix = .localToWorldMatrix
		System.Single single = localToWorldMatrix.m01
		System.Single single2 = localToWorldMatrix.m02
		System.Single single3 = localToWorldMatrix.m03

		System.Boolean boolean = UnityEngine.Matrix4x4.op_Inequality()

		if (boolean != False)
		    this._CurrentTransformLocalToWorld = local10
		    this._CurrentTransformLocalToWorld.m01 = single
		    this._CurrentTransformLocalToWorld.m02 = single2
		    this._CurrentTransformLocalToWorld.m03 = single3

		    this.RecalculateGizmoPositions()
		endif
        

		Unity.Entities.World world = ProjectM.WorldUtility.FindWorld("Editor World", True) //(String name, Boolean includeInactive)

		if (world != 0)
            goto INSN_181200519
        endif

		INSN_181200519:

		System.Boolean isCreated = world.IsCreated
		this._HasWorld = isCreated
		this._HasEntityPrefab = local2

		if (isCreated == False)
            goto INSN_1812008B1
        endif
		Unity.Entities.World _PreviewWorld = this._PreviewWorld

		if (_PreviewWorld == isCreated)
            goto INSN_1812005C4
        endif

		if (_PreviewWorld == 0)
            goto INSN_1812005B2
        endif

		System.Boolean isCreated2 = _PreviewWorld.IsCreated

		if (isCreated2 == False)
            goto INSN_1812005B2
        endif
		Unity.Entities.World _PreviewWorld2 = this._PreviewWorld

		Unity.Entities.EntityManager entityManager = _PreviewWorld2.EntityManager
		Unity.Entities.Entity _PreviewEntity = this._PreviewEntity

		System.Boolean boolean2 = .Exists(_PreviewEntity) //(Entity entity)

		if (boolean2 == False)
            goto INSN_1812005B2
        endif
		Unity.Entities.World _PreviewWorld3 = this._PreviewWorld

		Unity.Entities.EntityManager entityManager2 = _PreviewWorld3.EntityManager
		Unity.Entities.Entity _PreviewEntity2 = this._PreviewEntity

		.DestroyEntity(_PreviewEntity2) //(Entity entity)

		INSN_1812005B2:
		ulong local40 = 0

		[instruction error - managed method being called is null]
		this._PreviewEntity = entityManager2

		INSN_1812005C4:
		this._PreviewWorld = entityManager2
		ProjectM.PrefabGuidComponent _Prefab = this._Prefab
		ulong local43 = 0

		System.Boolean boolean3 = UnityEngine.Object.op_Inequality(_Prefab, local43) //(Object x, Object y)

		if (boolean3 == False)
            goto INSN_181200876
        endif

		if (this._InPrefabPreviewForOtherTarget != False)
            goto INSN_181200876
        endif
		ulong local45 = 0
		UnityEngine.Matrix4x4 _CurrentTransformLocalToWorld = this._CurrentTransformLocalToWorld
		System.Single single4 = this._CurrentTransformLocalToWorld.m01
		System.Single single5 = this._CurrentTransformLocalToWorld.m02
		System.Single single6 = this._CurrentTransformLocalToWorld.m03

		Unity.Mathematics.float4x4 float4x4 = Unity.Mathematics.float4x4.op_Implicit()
		ProjectM.PrefabGuidComponent _Prefab2 = this._Prefab
		Unity.Mathematics.float4 float4 = float4x4.c1

		System.Int32 guidHash = _Prefab2.GuidHash
		Unity.Entities.World _PreviewWorld4 = this._PreviewWorld

		Unity.Entities.EntityManager entityManager3 = _PreviewWorld4.EntityManager
		Unity.Entities.Entity _PreviewEntity3 = this._PreviewEntity
		ulong local63 = 0

		System.Boolean boolean4 = _PreviewWorld4.Exists(_PreviewEntity3) //(Entity entity)

		if (boolean4 == False)
            goto INSN_1812007B9
        endif

		if (local4 == 0)
            goto INSN_181200880
        endif
		Unity.Entities.World _PreviewWorld5 = this._PreviewWorld

		Unity.Entities.EntityManager entityManager4 = _PreviewWorld5.EntityManager
		Unity.Entities.Entity _PreviewEntity4 = this._PreviewEntity

		_PreviewWorld5.SetComponentData<ProjectM.PrefabPreview>(_PreviewEntity4, local63) //(Entity entity, T componentData)

		INSN_1812007B9:
		Unity.Entities.World _PreviewWorld6 = this._PreviewWorld

		Unity.Entities.EntityManager entityManager5 = _PreviewWorld6.EntityManager

		Unity.Entities.Entity entity = _PreviewWorld6.CreateEntity()
		Unity.Entities.World _PreviewWorld7 = this._PreviewWorld
		this._PreviewEntity = entity

		Unity.Entities.EntityManager entityManager6 = _PreviewWorld7.EntityManager
		Unity.Entities.Entity _PreviewEntity5 = this._PreviewEntity

		System.Boolean boolean5 = _PreviewWorld7.AddComponentData<ProjectM.PrefabPreview>(_PreviewEntity5, local63) //(Entity entity, T componentData)

		INSN_181200876:

		this.ResetEntityPreview()

		INSN_181200880:
		Unity.Entities.World _PreviewWorld8 = this._PreviewWorld

		Unity.Entities.EntityManager entityManager7 = _PreviewWorld8.EntityManager
		Unity.Entities.Entity _PreviewEntity6 = this._PreviewEntity

		System.Boolean boolean6 = _PreviewWorld8.HasComponent<ProjectM.PrefabPreviewInstance>(_PreviewEntity6) //(Entity entity)
		this._HasEntityPrefab = boolean6

		INSN_1812008B1:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.PrefabGizmoDrawer
	System.Void RecalculateGizmoPositions()
		UnityEngine.Matrix4x4 _CurrentTransformLocalToWorld = this._CurrentTransformLocalToWorld
		System.Single single = this._CurrentTransformLocalToWorld.m01
		System.Single single2 = this._CurrentTransformLocalToWorld.m02
		System.Single single3 = this._CurrentTransformLocalToWorld.m03

		Unity.Mathematics.float4x4 float4x4 = Unity.Mathematics.float4x4.op_Implicit()
		ulong local7 = 0
		System.Collections.Generic.List`1<ProjectM.PrefabGizmoDrawer/CachedGizmo> _Cache = this._Cache
		System.Int32 32 = 32

		while (local7 < )
		    ulong local12 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		    T[] _items = _Cache._items
		     local14 = _items[]
		      = .

		    System.Boolean boolean = UnityEngine.Object.op_Equality()

		    if (boolean == False)
		          = .

		        UnityEngine.Transform transform = .transform

		        UnityEngine.Matrix4x4 localToWorldMatrix = .localToWorldMatrix
		        System.Single single4 = localToWorldMatrix.m01
		        System.Single single5 = localToWorldMatrix.m02
		        System.Single single6 = localToWorldMatrix.m03

		        Unity.Mathematics.float4x4 float4x42 = Unity.Mathematics.float4x4.op_Implicit()

		        Unity.Mathematics.float4x4 float4x43 = Unity.Mathematics.math.mul()

		        Unity.Mathematics.float3 position = MathExtensions.GetPosition()
		        System.Single single7 = position.z

		        [instruction error - managed method being called is null]
		          = single7.
		        local14. = single7

		        Unity.Mathematics.quaternion rotation = MathExtensions.GetRotation()

		        [instruction error - managed method being called is null]
		        local14. = constant43

		        Unity.Mathematics.float3 scale = MathExtensions.GetScale()
		        System.Single single8 = scale.z

		        [instruction error - managed method being called is null]
		          = single8.
		        local14. = single8
		    endif
            
		    System.Collections.Generic.List`1<ProjectM.PrefabGizmoDrawer/CachedGizmo> _Cache2 = this._Cache
		    local7 += 1
		     += 8
		endwhile
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.PrefabGizmoDrawer
	System.Void UpdateGizmoCache()
		System.Collections.Generic.List`1<ProjectM.PrefabGizmoDrawer/CachedGizmo> _Cache = this._Cache

		_Cache.Clear()
		ProjectM.PrefabGuidComponent _Prefab = this._Prefab
		ulong local4 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(_Prefab, local4) //(Object x, Object y)

		if (boolean != False)
		    ProjectM.PrefabGuidComponent _Prefab2 = this._Prefab
		    ulong local7 = 0

		    UnityEngine.MeshRenderer[] componentsInChildren = _Prefab2.GetComponentsInChildren<UnityEngine.MeshRenderer>(local7) //(Boolean includeInactive)
		    ulong local9 = 0
		    System.Int32 length = componentsInChildren.Length

		    if (local9 < length)
		        UnityEngine.MeshRenderer meshRenderer = componentsInChildren[local9]

		        UnityEngine.MeshFilter component = meshRenderer.GetComponent<UnityEngine.MeshFilter>()
		        ulong local14 = 0

		        System.Boolean boolean2 = UnityEngine.Object.op_Equality(component, local14) //(Object x, Object y)

		        if (boolean2 == False)
		            ProjectM.PrefabGizmoDrawer/CachedGizmo cachedGizmo = new ProjectM.PrefabGizmoDrawer/CachedGizmo()

		            cachedGizmo..ctor()
		            cachedGizmo.MeshFilter = component
		            System.Collections.Generic.List`1<ProjectM.PrefabGizmoDrawer/CachedGizmo> _Cache2 = this._Cache

		            _Cache2.Add(cachedGizmo) //(T item)
		        endif
                
		        local9 += 1
		    endif
            

		    this.RecalculateGizmoPositions()
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.PrefabGizmoDrawer
	System.Void OnDisable()

		this.ResetEntityPreview()
		this._HasEntityPrefab = False
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.PrefabGizmoDrawer
	System.Void OnDrawGizmos(UnityEngine.Transform transform)



	Generated Pseudocode:

	Declaring Type: ProjectM.PrefabGizmoDrawer
	System.Boolean IsNaN(UnityEngine.Quaternion q)

		[instruction error - managed method being called is null]

		if ( == 0)

		    [instruction error - managed method being called is null]

		    if ( == 0)

		        [instruction error - managed method being called is null]

		        if ( == 0)

		            [instruction error - managed method being called is null]
		            return 
		        endif
                
		        return True



	Generated Pseudocode:

	Declaring Type: ProjectM.PrefabGizmoDrawer
	System.Void OnDrawGizmosSelected(UnityEngine.Transform transform)



	Generated Pseudocode:

	Declaring Type: ProjectM.PrefabGizmoDrawer
	System.Boolean TryGetWorld(Unity.Entities.World& world)

		Unity.Entities.World world = ProjectM.WorldUtility.FindWorld("Editor World", True) //(String name, Boolean includeInactive)
		world. = world

		if (constant6 == 0)
		    ulong local4 = 0
		    return local4
		endif
        

		[instruction error - managed method being called is null]
		return world



	Generated Pseudocode:

	Declaring Type: ProjectM.PrefabGizmoDrawer
	System.Void .ctor()
		System.Collections.Generic.List`1<ProjectM.PrefabGizmoDrawer/CachedGizmo> list = new System.Collections.Generic.List`1<ProjectM.PrefabGizmoDrawer/CachedGizmo>()

		list..ctor()
		this._Cache = list
		ulong local2 = 0

		this.Update_Step1_StageState(local2) //(Transform transform)
		return


