Type: SnappingPointUtilities


	Generated Pseudocode:

	Declaring Type: ProjectM.SnappingPointUtilities
	static System.Boolean TryFindSnappingPoint(Unity.Entities.EntityManager entityManager, Unity.Physics.CollisionWorld collisionWorld, Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> prefabLookupMap, ProjectM.PrefabGUID forBlueprintPrefab, ProjectM.Shared.Mathematics.Ray mouseRay, Unity.Mathematics.float3 mouseWorldPosition, System.Boolean requireRaycastHit, System.Single rotationToMatch, Unity.Collections.NativeList`1<Unity.Entities.Entity> targetEntities, ProjectM.SnappingPointUtilities/ClosestSnappingPoint& result)
		System.Int32 local10 = forBlueprintPrefab.GuidHash
		ulong local11 = 0
		ulong local16 = 0

		[instruction error - managed method being called is null]
		System.Int64 local17 = 0x80000000

		Unity.Physics.RaycastInput ray = ProjectM.Physics.Raycasting.GetRay()
		  = ray.
		Unity.Physics.QueryContext queryContext = ray.QueryContext
		System.UInt32 numColliderKeyBits = ray.QueryContext.NumColliderKeyBits
		  = ray.
		  = ray.

		..ctor()
		  = collisionWorld.
		  = collisionWorld.
		  = collisionWorld.
		  = collisionWorld.
		  = collisionWorld.
		  = collisionWorld.
		  = ray.
		  = ray.
		  = ray.

		System.Boolean boolean = ProjectM.Physics.Raycasting.RunSingleFrontFace()
		ulong local34 = 0

		if (boolean != False)
		    ulong local35 = 0
		    ulong local36 = 0

		    System.Int32 length = .Length

		    if (length > 0)

		        T item = .Item
		        ulong local39 = 0
		          = .
		          = .

		        [instruction error - managed method being called is null]

		        [instruction error - managed method being called is null]

		        if (item == 0)

		            if (local35 <= constant50)
                        goto INSN_181E27B2D
                    endif
		        endif
                

		        INSN_181E27B2D:
		        local36 += 1

		        System.Int32 length2 = .Length
		    endif
            
		    ulong local43 = 0
		    ulong local44 = 0

		    System.Int32 length3 = .Length

		    if (length3 <= 0)
                goto INSN_181E27FEF
            endif

		    T item2 = .Item
		      = .
		      = .

		    [instruction error - managed method being called is null]

		    if (item2 != 0)
                goto INSN_181E27FBB
            endif

		    System.Boolean boolean2 = local44.HasComponent<ProjectM.Tiles.SnappingPoint>(local44) //(Entity entity)

		    if (boolean2 == False)
                goto INSN_181E27FBB
            endif

		    Unity.Entities.DynamicBuffer`1<ProjectM.Tiles.SnappingPoint> buffer = local44.GetBuffer<ProjectM.Tiles.SnappingPoint>(local44) //(Entity entity)

		    System.Boolean boolean3 = local44.HasComponent<ProjectM.Tiles.SnappingPointCollider>(local44) //(Entity entity)

		    if (boolean3 == False)
                goto INSN_181E27FBB
            endif

		    Unity.Entities.DynamicBuffer`1<ProjectM.Tiles.SnappingPointCollider> buffer2 = local44.GetBuffer<ProjectM.Tiles.SnappingPointCollider>(local44) //(Entity entity)

		    Unity.Collections.NativeArray`1<Unity.Physics.RigidBody> bodies = local44.Bodies
		    System.Void* local54 = bodies.m_Buffer
		    collisionWorld += collisionWorld

		    Unity.Physics.Collider value = local54.Value

		    Unity.Physics.ColliderType type = value.Type

		    Unity.Physics.Collider value2 = value.Value

		    Unity.Physics.ColliderType type2 = value2.Type

		    System.String string = .ToString()
		    ulong local63 = 0

		    System.String string2 = System.String.Concat("Collider type not supported! Type: ", string) //(String str0, String str1)
		    ulong local65 = 0

		    UnityEngine.Debug.LogError(string2) //(Object message)

		    T value3 = string2.Value

		    System.Boolean leaf = value3.GetLeaf(local65, local63) //(ColliderKey key, ChildCollider& leaf)
		    ulong local69 = 0

		    System.Int32 length4 = value3.Length

		    if (length4 <= 0)
                goto INSN_181E27FB4
            endif

		    T item3 = value3.Item
		      = .

		    T item4 = value3.Item
		      = .

		    System.Boolean isInPointPrefabsSet = ProjectM.SnappingPointUtilities.IsInPointPrefabsSet()

		    if (isInPointPrefabsSet == False)
                goto INSN_181E27F93
            endif

		    System.Boolean boolean4 = ProjectM.SnappingPointUtilities.FilterPointMatchingRotation()

		    if (boolean4 == False)
                goto INSN_181E27F93
            endif
		      = boolean4.
		    value3. = constant89
		      = boolean4.
		    value3. = constant69
		      = boolean4.
		    value3. = constant89
		      = boolean4.
		    value3. = constant69
		      = boolean4.
		    value3. = constant89
		      = boolean4.
		    value3. = constant69
		      = boolean4.
		    value3. = constant89
		    value3. = constant69
		      = boolean4.
		    value3. = constant91
		      = boolean4.
		    value3. = constant69
		      = boolean4.
		    value3. = constant91
		      = boolean4.
		      = boolean4.
		    value3. = constant69
		    value3. = constant91
		    value3. = boolean4

		    System.Boolean boolean5 = ProjectM.ColliderPicking.CompareColliders()

		    if (boolean5 == False)
                goto INSN_181E27F93
            endif

		    if ( == 0)
                goto INSN_181E27F49
            endif

		    if (local17 != boolean5)
                goto INSN_181E27F93
            endif

		    if (local43 <= numColliderKeyBits)
                goto INSN_181E27F93
            endif

		    INSN_181E27F49:

		    value3..ctor()

		    INSN_181E27F93:
		    local69 += 1

		    System.Int32 length5 = value3.Length

		    INSN_181E27FB4:

		    INSN_181E27FBB:
		    string2 += 1

		    System.Int32 length6 = .Length
		    ulong local82 = 0

		    INSN_181E27FEF:

		    if ( != 0)
                goto INSN_181E2835B
            endif
		    ulong local83 = 0

		    System.Int32 length7 = .Length

		    if (length7 <= 0)
                goto INSN_181E2835B
            endif

		    T item5 = .Item
		      = .
		      = .

		    System.Boolean boolean6 = .HasComponent<ProjectM.Tiles.SnappingPoint>()

		    if (boolean6 == False)
                goto INSN_181E28337
            endif

		    Unity.Entities.DynamicBuffer`1<ProjectM.Tiles.SnappingPoint> buffer3 = .GetBuffer<ProjectM.Tiles.SnappingPoint>()

		    System.Boolean boolean7 = .HasComponent<ProjectM.Tiles.SnappingPointClosestTo>()

		    if (boolean7 == False)
                goto INSN_181E28337
            endif

		    Unity.Entities.DynamicBuffer`1<ProjectM.Tiles.SnappingPointClosestTo> buffer4 = .GetBuffer<ProjectM.Tiles.SnappingPointClosestTo>()
		    ulong local90 = 0

		    System.Int32 length8 = .Length

		    if (length8 <= 0)
                goto INSN_181E28337
            endif

		    ProjectM.Tiles.SnappingPointClosestTo item6 = .Item
		    System.Int32 local93 = item6.SnappingPointIndex

		    T item7 = .Item
		      = .

		    System.Boolean isInPointPrefabsSet2 = ProjectM.SnappingPointUtilities.IsInPointPrefabsSet()

		    if (isInPointPrefabsSet2 == False)
                goto INSN_181E28314
            endif

		    System.Boolean boolean8 = ProjectM.SnappingPointUtilities.FilterPointMatchingRotation()

		    if (boolean8 == False)
                goto INSN_181E28314
            endif

		    Unity.Transforms.LocalToWorld componentData = .GetComponentData<Unity.Transforms.LocalToWorld>()
		      = componentData.
		      = componentData.
		      = componentData.

		    Unity.Mathematics.quaternion rotation = .Rotation

		    [instruction error - managed method being called is null]
		      = rotation.

		    Unity.Mathematics.float3 position = .Position
		      =  * .

		    if (constant126 <= local82)
                goto INSN_181E282D9
            endif

		    if (constant31 > constant126)
                goto INSN_181E28314
            endif

		    INSN_181E282D9:

		    ..ctor()

		    INSN_181E28314:
		    local90 += 1

		    System.Int32 length9 = .Length

		    INSN_181E28337:
		    local83 += 1

		    System.Int32 length10 = .Length
		endif
        

		.Dispose()
		ulong local111 = 0
		System.Int32 100 = 100

		if ( != local111)
            goto INSN_181E28749
        endif

		if ( != local111)
            goto INSN_181E28743
        endif
		ulong local112 = 0

		System.Int32 length11 = local17.Length

		if (length11 <= 0)
            goto INSN_181E28743
        endif

		Unity.Entities.Entity item8 = local17.Item

		System.Boolean boolean9 = local17.HasComponent<ProjectM.Tiles.SnappingPoint>(item8) //(Entity entity)

		if (boolean9 == False)
            goto INSN_181E2871E
        endif

		Unity.Entities.DynamicBuffer`1<ProjectM.Tiles.SnappingPoint> buffer5 = local17.GetBuffer<ProjectM.Tiles.SnappingPoint>(item8) //(Entity entity)

		System.Boolean boolean10 = local17.HasComponent<ProjectM.Tiles.SnappingPointClosestTo>(item8) //(Entity entity)

		if (boolean10 == False)
            goto INSN_181E2871E
        endif

		Unity.Entities.DynamicBuffer`1<ProjectM.Tiles.SnappingPointClosestTo> buffer6 = local17.GetBuffer<ProjectM.Tiles.SnappingPointClosestTo>(item8) //(Entity entity)
		ulong local119 = 0

		System.Int32 length12 = local17.Length

		if (length12 <= 0)
            goto INSN_181E2871E
        endif

		ProjectM.Tiles.SnappingPointClosestTo item9 = local17.Item
		System.Int32 local122 = item9.SnappingPointIndex

		T item10 = local17.Item
		  = .

		System.Boolean isInPointPrefabsSet3 = ProjectM.SnappingPointUtilities.IsInPointPrefabsSet()

		if (isInPointPrefabsSet3 == False)
            goto INSN_181E286FD
        endif

		System.Boolean boolean11 = ProjectM.SnappingPointUtilities.FilterPointMatchingRotation()

		if (boolean11 == False)
            goto INSN_181E286FD
        endif

		Unity.Transforms.LocalToWorld componentData2 = local17.GetComponentData<Unity.Transforms.LocalToWorld>(local119) //(Entity entity)
		  = componentData2.
		  = componentData2.
		  = componentData2.

		Unity.Mathematics.quaternion rotation2 = local17.Rotation

		[instruction error - managed method being called is null]
		  = rotation2.

		Unity.Mathematics.float3 position2 = local17.Position
		System.Single single = position2.z
		  = single.
		  =  * .

		if (constant31 <= local34)
            goto INSN_181E286AE
        endif

		if (queryContext > constant31)
            goto INSN_181E286FD
        endif

		INSN_181E286AE:
		local17. = constant31
		local17. = item8
		local17. = single
		local17.m_value = constant153
		local17. = constant31
		local17. = single
		local17. = collisionWorld

		INSN_181E286FD:
		local119 += 1

		System.Int32 length13 = local17.Length

		INSN_181E2871E:
		item8 += 1

		System.Int32 length14 = item9.Length

		INSN_181E28743:

		INSN_181E28749:

		Unity.Entities.Entity value4 = item9.Value
		  = value4.
		local17.m_value = constant163
		local17. = item9

		Unity.Transforms.LocalToWorld componentData3 = item9.GetComponentData<Unity.Transforms.LocalToWorld>()
		local17. = constant165
		  = componentData3.
		local17. = constant163
		  = componentData3.
		local17. = constant165
		  = componentData3.
		local17. = local119
		System.Int64 local140 = 1
		local17. = constant163
		return local140



	Generated Pseudocode:

	Declaring Type: ProjectM.SnappingPointUtilities
	static System.Boolean FilterPointMatchingRotation(Unity.Entities.EntityManager entityManager, ProjectM.Tiles.SnappingPoint point, Unity.Entities.Entity tileModel, System.Single userRotation)
		System.Boolean onlySnapToMatchingRotation = point.OnlySnapToMatchingRotation

		if (onlySnapToMatchingRotation == False)

		    if (onlySnapToMatchingRotation == False)
                goto INSN_181E27325
            endif
		endif
        

		Unity.Transforms.LocalToWorld componentData = .GetComponentData<Unity.Transforms.LocalToWorld>()
		  = componentData.
		  = componentData.
		  = componentData.

		Unity.Mathematics.quaternion rotation = .Rotation

		System.Single angleFromQuaternion = ProjectM.Tiles.TileUtility.GetAngleFromQuaternion()

		ProjectM.Tiles.TileRotation tileRotationFromEulerY = ProjectM.Tiles.TileUtility.GetTileRotationFromEulerY()

		ProjectM.Tiles.TileRotation tileRotationFromEulerY2 = ProjectM.Tiles.TileUtility.GetTileRotationFromEulerY(userRotation) //(Single eulerY)
		System.Boolean onlySnapToMatchingRotation2 = point.OnlySnapToMatchingRotation

		if (onlySnapToMatchingRotation2 != False)
            goto INSN_181E27341
        endif

		if (onlySnapToMatchingRotation2 == False)
            goto INSN_181E27345
        endif

		if (tileRotationFromEulerY == tileRotationFromEulerY2)
            goto INSN_181E27325
        endif
		ulong local17 = 0

		ProjectM.Tiles.TileRotation tileRotationFromEulerY3 = ProjectM.Tiles.TileUtility.GetTileRotationFromEulerY(userRotation) //(Single eulerY)

		if (tileRotationFromEulerY != tileRotationFromEulerY3)
            goto INSN_181E27345
        endif

		INSN_181E27325:
		return True

		INSN_181E27341:

		if (tileRotationFromEulerY == local17)
            goto INSN_181E27325
        endif

		INSN_181E27345:



	Generated Pseudocode:

	Declaring Type: ProjectM.SnappingPointUtilities
	static System.Boolean IsInPointPrefabsSet(Unity.Entities.EntityManager entityManager, Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> prefabLookupMap, ProjectM.Tiles.SnappingPoint point, Unity.Entities.Entity pointOwnerEntity, ProjectM.PrefabGUID prefabToPlaceOrMove)

		if (constant1 == 0)
		endif
        
		ulong local6 = 0
		ulong local7 = 0
		System.Boolean onlySnapToMatchingRotation = point.OnlySnapToMatchingRotation

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]

		if (onlySnapToMatchingRotation != False)
            goto INSN_181E2758F
        endif

		System.Boolean boolean = prefabLookupMap.TryGetValue()

		if (boolean == False)
            goto INSN_181E274FD
        endif

		Unity.Entities.DynamicBuffer`1<ProjectM.PrefabSetBuffer> buffer = prefabLookupMap.GetBuffer<ProjectM.PrefabSetBuffer>()

		System.Int32 length = prefabLookupMap.Length

		if (length <= 0)
            goto INSN_181E274F4
        endif

		ProjectM.PrefabSetBuffer item = prefabLookupMap.Item
		ProjectM.PrefabGUID local17 = item.PrefabGUID
		System.Int32 local18 = pointOwnerEntity.Index

		[instruction error - managed method being called is null]

		if (item != 0)
            goto INSN_181E274F1
        endif
		local6 += 1

		System.Int32 length2 = local18.Length

		INSN_181E274F1:

		INSN_181E274F4:

		INSN_181E274FD:

		ProjectM.PrefabGUID componentData = local18.GetComponentData<ProjectM.PrefabGUID>(pointOwnerEntity) //(Entity entity)

		System.String string = System.String.Format("SnappingPoint in TileModel {0} had an invalid LimitToPrefabSet! Could not find corresponding entity for PrefabGUID {1}", componentData, componentData) //(String format, Object arg0, Object arg1)

		UnityEngine.Debug.LogWarning(string) //(Object message)

		INSN_181E2758F:
		return True


