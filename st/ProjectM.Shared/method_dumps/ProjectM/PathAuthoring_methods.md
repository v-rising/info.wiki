Type: PathAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.PathAuthoring
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		. = 18446744073709551614
		ulong local4 = 0
		ulong local5 = 0

		System.Boolean boolean = .AddComponent<ProjectM.PersistenceV2/StoreSubSceneEntity>(entity) //(Entity entity)

		UnityEngine.GameObject gameObject = base.gameObject

		ProjectM.ConversionUtilities.RemoveECSTransform(conversionSystem, gameObject) //(GameObjectConversionSystem conversionSystem, GameObject gameObject)
		ulong local10 = 0

		[instruction error - managed method being called is null]
		System.Int32 2 = 2

		..ctor(2) //(Allocator allocator)

		System.Collections.Generic.List`1<ProjectM.PathNodeAuthoring> nodes = this.GetNodes()

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean2 = .MoveNext()

		if (boolean2 != False)

		    Unity.Entities.Entity primaryEntity = conversionSystem.GetPrimaryEntity(local4) //(Component component)

		    UnityEngine.GameObject gameObject2 = local4.gameObject

		    ProjectM.ConversionUtilities.RemoveECSTransform(conversionSystem, gameObject2) //(GameObjectConversionSystem conversionSystem, GameObject gameObject)

		    System.Boolean boolean3 = .AddComponent<ProjectM.PersistenceV2/StoreSubSceneEntity>(primaryEntity) //(Entity entity)

		    UnityEngine.Transform transform = local4.transform

		    UnityEngine.Vector3 position = .position
		    System.Single single = position.z

		    [instruction error - managed method being called is null]
		      = single.

		    System.Boolean boolean4 = .AddComponentData<ProjectM.PathWaypointNode>()

		    if ( != 0)
		          = local4.

		        if ( != 0)

		            UnityEngine.Transform transform2 = local4.transform

		            UnityEngine.Quaternion rotation = .rotation

		            [instruction error - managed method being called is null]
		            ulong local36 = 0

		            ..ctor()
		        else
		            ulong local38 = 0
		        endif
                

		        System.Boolean boolean5 = .AddComponentData<ProjectM.PathWaypointNodeWait>()
		    endif
            

		    .Add()
		    ulong local40 = 0

		    [instruction error - managed method being called is null]

		    [instruction error - managed method being called is null]

		    if (boolean4 != False)
		    endif
            
		    ulong local43 = 0

		    .Dispose()

		    if (local42 != 0)
                goto INSN_181D372DC
            endif

		    System.Int32 length = .Length

		    if (length <= 0)
                goto INSN_181D3723E
            endif

		    Unity.Entities.Entity item = .Item

		    Unity.Entities.DynamicBuffer`1<ProjectM.PathWaypointNeighbours> dynamicBuffer = .AddBuffer<ProjectM.PathWaypointNeighbours>()

		    if (local43 == 0)
                goto INSN_181D37199
            endif
		    System.Int32 -1 = 4294967295

		    Unity.Entities.Entity item2 = .Item

		    System.Int32 int32 = .Add(item2) //(T elem)

		    INSN_181D37199:
		    System.Int32 1 = 1

		    System.Int32 length2 = .Length

		    if (1 == length2)
                goto INSN_181D371D9
            endif

		    Unity.Entities.Entity item3 = .Item

		    System.Int32 int322 = .Add(item3) //(T elem)

		    INSN_181D371D9:

		    if (local43 == 0)
                goto INSN_181D37222
            endif

		    System.Int32 length3 = .Length

		    if (length3 != 1)
                goto INSN_181D37222
            endif
		    ulong local54 = 0

		    Unity.Entities.Entity item4 = .Item

		    System.Int32 int323 = .Add(item4) //(T elem)

		    INSN_181D37222:

		    System.Int32 length4 = .Length

		    INSN_181D3723E:

		    System.Boolean boolean6 = .AddComponentData<ProjectM.PathSettings>()
		    return
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()

		    INSN_181D372DC:



	Generated Pseudocode:

	Declaring Type: ProjectM.PathAuthoring
	System.Collections.Generic.List`1<ProjectM.PathNodeAuthoring> GetNodes()
		ulong local2 = 0
		System.Collections.Generic.List`1<ProjectM.PathNodeAuthoring> list = new System.Collections.Generic.List`1<ProjectM.PathNodeAuthoring>()

		list..ctor()

		UnityEngine.Transform transform = base.transform

		System.Collections.IEnumerator enumerator = transform.GetEnumerator()

		if (enumerator == 0)
            goto INSN_181D3752A
        endif

		if (local2 < local9)
		    local2 += local2
		    local2 += 1
		endif
        
		  = enumerator.
		//UNKNOWN CLASS OFFSET READ HERE
		//UNKNOWN CLASS OFFSET READ HERE

		if ( != Transform)
            goto INSN_181D37497
        endif
		 += Transform
		//UNKNOWN CLASS OFFSET READ HERE
		enumerator += constant17

		INSN_181D37497:
		ulong local12 = 0

		if (enumerator == 0)
            goto INSN_181D3759C
        endif
		//UNKNOWN CLASS OFFSET READ HERE

		if ( != Transform)
            goto INSN_181D374CC
        endif

		INSN_181D374CC:
		ulong local14 = 0

		if (enumerator == 0)
            goto INSN_181D37594
        endif

		UnityEngine.GameObject gameObject = enumerator.gameObject

		System.Boolean boolean = gameObject.TryGetComponent<ProjectM.PathNodeAuthoring>(local2) //(T& component)

		if (boolean != False)
		endwhile
        
		goto INSN_181D375A9
        

		list.Add(local2) //(T item)

		INSN_181D3752A:

		if (local2 == 0)
            goto INSN_181D3756B
        endif

		INSN_181D3756B:

		if (local18 != 0)
            goto INSN_181D375AF
        endif
		return list
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_181D37594:

		INSN_181D3759C:
		throw new System.NullReferenceException()

		INSN_181D375A9:
		throw new System.NullReferenceException()

		INSN_181D375AF:



	Generated Pseudocode:

	Declaring Type: ProjectM.PathAuthoring
	System.Void .ctor()

		UnityEngine.Color white = UnityEngine.Color.white
		this.IsVisible = True
		this.PathColor = constant2

		base..ctor()
		return


