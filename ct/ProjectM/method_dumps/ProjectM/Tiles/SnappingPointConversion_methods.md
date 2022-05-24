Type: SnappingPointConversion


	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.SnappingPointConversion
	System.Void OnUpdate()

		Unity.Entities.EntityQueryBuilder entities = .Entities
		System.Int32 112 = 112
		  = entities.
		  = entities.
		  = entities.
		  = entities.

		..ctor(this, {'<OnUpdate>b__0_0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		.ForEach<ProjectM.Tiles.TileModelComponent>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.SnappingPointConversion
	System.Void .ctor()

		this.OnCreateForCompiler()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.SnappingPointConversion
	System.Void <OnUpdate>b__0_0(ProjectM.Tiles.TileModelComponent tileModelComponent)
		ulong local2 = 0
		ulong local3 = 0

		Unity.Entities.Entity primaryEntity = base.GetPrimaryEntity(tileModelComponent) //(Component component)

		ProjectM.Tiles.SnappingPointComponent[] componentsInChildren = tileModelComponent.GetComponentsInChildren<ProjectM.Tiles.SnappingPointComponent>()

		if (componentsInChildren.Length != local3)
		    ulong local7 = 0

		    Unity.Entities.EntityManager dstEntityManager = base.DstEntityManager

		    Unity.Entities.DynamicBuffer`1<ProjectM.Tiles.SnappingPoint> dynamicBuffer = this.AddBuffer<ProjectM.Tiles.SnappingPoint>(local7) //(Entity entity)
		    System.Collections.Generic.List`1<UnityEngine.Transform> list = new System.Collections.Generic.List`1<UnityEngine.Transform>()

		    list..ctor()
		    System.Int32 length = componentsInChildren.Length

		    if (local3 < length)
		        ProjectM.Tiles.SnappingPointComponent snappingPointComponent = componentsInChildren[local3]

		        UnityEngine.Transform transform = snappingPointComponent.transform
		        UnityEngine.Transform alternativePoint = snappingPointComponent.AlternativePoint
		        ulong local17 = 0

		        System.Boolean boolean = UnityEngine.Object.op_Inequality(alternativePoint, local17) //(Object x, Object y)

		        if (boolean != False)
		        endif
                

		        System.Boolean boolean2 = list.Contains(transform) //(T item)

		        if (boolean2 != False)
                    goto INSN_181E26EF1
                endif

		        list.Add(transform) //(T item)

		        UnityEngine.Vector3 position = list.position
		        System.Single single = position.z

		        [instruction error - managed method being called is null]
		          = single.

		        UnityEngine.Quaternion rotation = list.rotation

		        UnityEngine.Vector3 eulerAngles = list.eulerAngles
		        ProjectM.PrefabSet limitToPrefabSet = snappingPointComponent.LimitToPrefabSet
		        System.Boolean snapRotation = snappingPointComponent.SnapRotation
		        ulong local33 = 0

		        System.Boolean boolean3 = UnityEngine.Object.op_Inequality(limitToPrefabSet, local33) //(Object x, Object y)

		        if (boolean3 != False)
                    goto INSN_181E26E65
                endif

		        INSN_181E26E65:
		        ProjectM.PrefabSet limitToPrefabSet2 = snappingPointComponent.LimitToPrefabSet

		        ProjectM.PrefabGUID prefabGuid = limitToPrefabSet2.GetPrefabGuid()
		        System.Boolean onlySnapToMatchingRotation = snappingPointComponent.OnlySnapToMatchingRotation
		        ulong local40 = 0
		        System.Boolean onlySnapToMatchingRotationOrMirrored = snappingPointComponent.OnlySnapToMatchingRotationOrMirrored

		        Unity.Entities.EntityManager dstEntityManager2 = base.DstEntityManager

		        Unity.Entities.DynamicBuffer`1<ProjectM.Tiles.SnappingPoint> buffer = this.GetBuffer<ProjectM.Tiles.SnappingPoint>(local40) //(Entity entity)

		        System.Int32 int32 = this.Add(local40) //(T elem)

		        INSN_181E26EF1:
		        ulong local45 = 0

		        Unity.Physics.Authoring.PhysicsShapeAuthoring component = snappingPointComponent.GetComponent<Unity.Physics.Authoring.PhysicsShapeAuthoring>()
		        ulong local48 = 0

		        System.Boolean boolean4 = UnityEngine.Object.op_Inequality(component, local48) //(Object x, Object y)

		        if (boolean4 == False)
                    goto INSN_181E26FBB
                endif

		        if (snappingPointComponent.SnappingPointType != -3)
                    goto INSN_181E26FBB
                endif

		        UnityEngine.Transform transform2 = component.transform

		        UnityEngine.Vector3 position2 = component.position
		        System.Single single2 = position2.z

		        [instruction error - managed method being called is null]
		          = single2.

		        System.Boolean boolean5 = ProjectM.ColliderPicking.TryCreateColliderBlob()

		        INSN_181E26FBB:

		        System.Boolean isCreated = component.IsCreated

		        Unity.Entities.EntityManager dstEntityManager3 = base.DstEntityManager

		        if (isCreated != False)
                    goto INSN_181E270B3
                endif

		        System.Boolean boolean6 = this.HasComponent<ProjectM.Tiles.SnappingPointClosestTo>(primaryEntity) //(Entity entity)

		        if (boolean6 != False)
                    goto INSN_181E27038
                endif
		        ulong local62 = 0

		        Unity.Entities.EntityManager dstEntityManager4 = base.DstEntityManager

		        Unity.Entities.DynamicBuffer`1<ProjectM.Tiles.SnappingPointClosestTo> dynamicBuffer2 = this.AddBuffer<ProjectM.Tiles.SnappingPointClosestTo>(local62) //(Entity entity)

		        INSN_181E27038:

		        System.Int32 int322 = list.IndexOf(transform) //(T item)
		        System.Single radius = snappingPointComponent.Radius
		        ulong local67 = 0

		        Unity.Entities.EntityManager dstEntityManager5 = base.DstEntityManager

		        Unity.Entities.DynamicBuffer`1<ProjectM.Tiles.SnappingPointClosestTo> buffer2 = this.GetBuffer<ProjectM.Tiles.SnappingPointClosestTo>(local67) //(Entity entity)

		        System.Int32 int323 = this.Add(int322) //(T elem)
		        local3 += 1

		        INSN_181E270B3:

		        System.Boolean boolean7 = this.HasComponent<ProjectM.Tiles.SnappingPointCollider>()

		        if (boolean7 != False)
                    goto INSN_181E270F1
                endif
		        ulong local72 = 0

		        Unity.Entities.EntityManager dstEntityManager6 = base.DstEntityManager

		        Unity.Entities.DynamicBuffer`1<ProjectM.Tiles.SnappingPointCollider> dynamicBuffer3 = this.AddBuffer<ProjectM.Tiles.SnappingPointCollider>(local72) //(Entity entity)

		        INSN_181E270F1:

		        System.Int32 int324 = list.IndexOf(transform) //(T item)
		        ulong local76 = 0
		        System.Int32 priority = snappingPointComponent.Priority

		        Unity.Entities.EntityManager dstEntityManager7 = base.DstEntityManager

		        Unity.Entities.DynamicBuffer`1<ProjectM.Tiles.SnappingPointCollider> buffer3 = this.GetBuffer<ProjectM.Tiles.SnappingPointCollider>(local76) //(Entity entity)

		        System.Int32 int325 = this.Add(local76) //(T elem)
		        local3 += 1
		    endif
            
		    return
		    throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.SnappingPointConversion
	System.Void OnCreateForCompiler()

		base..ctor()
		return


