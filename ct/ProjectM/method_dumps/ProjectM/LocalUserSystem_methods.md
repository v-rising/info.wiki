Type: LocalUserSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.LocalUserSystem
	System.Void OnCreate()
		Unity.Entities.ComponentType[] local1 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.CameraRequest>()
		local1[0] = componentType

		[instruction error - managed method being called is null]
		this._CameraRequest = constant20
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadWrite<ProjectM.Network.SetLocalUserIndexEvent>()
		local4[0] = componentType2

		[instruction error - managed method being called is null]
		this._SetLocalUserEventQuery = constant26
		Unity.Entities.ComponentType[] local7 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.User>()
		local7[0] = componentType3

		[instruction error - managed method being called is null]
		this._UserQuery = constant32
		Unity.Entities.EntityQueryDesc[] local10 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		Unity.Entities.ComponentType[] local13 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadOnly<ProjectM.CameraRequest>()
		local13[0] = componentType4

		Unity.Entities.ComponentType componentType5 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.SetLocalUserIndexEvent>()
		local13[1] = componentType5
		entityQueryDesc.Any = local13

		if (componentType5 != 0)
		    local10[0] = entityQueryDesc

		    [instruction error - managed method being called is null]
		    this._RunSystemQuery = constant49

		    Unity.Entities.World world = base.World

		    ProjectM.PrefabCollectionSystem existingSystem = world.GetExistingSystem<ProjectM.PrefabCollectionSystem>()
		    this._PrefabCollectionSystem = existingSystem
		    ulong local21 = 0

		    Unity.Entities.EntityManager entityManager = base.EntityManager

		    this.DestroyEntity(local21) //(EntityQuery entityQuery)
		    . = 1

		    Unity.Entities.EntityManager entityManager2 = base.EntityManager
		    Unity.Entities.ComponentType[] local27 = new Unity.Entities.ComponentType[1]

		    Unity.Entities.ComponentType componentType6 = Unity.Entities.ComponentType.ReadWrite<ProjectM.CameraRequest>()
		    ulong local29 = 0
		    local27[0] = componentType6

		    Unity.Entities.Entity entity = .CreateEntity(local27) //(ComponentType[] types)

		    Unity.Entities.EntityManager entityManager3 = base.EntityManager

		    this.SetComponentData<ProjectM.CameraRequest>(entity, local29) //(Entity entity, T componentData)

		    base.RequireForUpdate()

		    base.RequireSingletonForUpdate<ProjectM.Network.ClientNetworkState>()

		    base.RequireSingletonForUpdate<ProjectM.GameDataInitializedSingleton>()
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.LocalUserSystem
	System.Void ClearCameraRequest()

		Unity.Entities.EntityManager entityManager = base.EntityManager
		Unity.Entities.EntityQuery _CameraRequest = this._CameraRequest

		.DestroyEntity(_CameraRequest) //(EntityQuery entityQuery)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.LocalUserSystem
	System.Void SetOrbitCamera(System.Nullable`1<Unity.Entities.Entity> targetEntity, System.Nullable`1<Unity.Transforms.Translation> targetPosition)

		Unity.Entities.EntityManager entityManager = base.EntityManager
		Unity.Entities.EntityQuery _CameraRequest = this._CameraRequest

		.DestroyEntity(_CameraRequest) //(EntityQuery entityQuery)
		. = 0

		Unity.Entities.EntityManager entityManager2 = base.EntityManager
		Unity.Entities.ComponentType[] local10 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.CameraRequest>()
		local10[0] = componentType

		Unity.Entities.Entity entity = .CreateEntity(local10) //(ComponentType[] types)
		System.Boolean has_value = targetEntity.has_value

		Unity.Entities.EntityManager entityManager3 = base.EntityManager

		.SetComponentData<ProjectM.CameraRequest>()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.LocalUserSystem
	System.Void SetFreeCamera()
		ulong local1 = 0

		Unity.Entities.EntityManager entityManager = base.EntityManager
		Unity.Entities.EntityQuery _CameraRequest = this._CameraRequest

		.DestroyEntity(_CameraRequest) //(EntityQuery entityQuery)
		. = 0

		Unity.Entities.EntityManager entityManager2 = base.EntityManager
		Unity.Entities.ComponentType[] local8 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.CameraRequest>()
		local8[0] = componentType

		Unity.Entities.Entity entity = .CreateEntity(local8) //(ComponentType[] types)
		ulong local13 = 0

		Unity.Entities.EntityManager entityManager3 = base.EntityManager

		.SetComponentData<ProjectM.CameraRequest>()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.LocalUserSystem
	System.Void SetStaticCamera()
		ulong local1 = 0

		Unity.Entities.EntityManager entityManager = base.EntityManager
		Unity.Entities.EntityQuery _CameraRequest = this._CameraRequest

		.DestroyEntity(_CameraRequest) //(EntityQuery entityQuery)
		. = 0

		Unity.Entities.EntityManager entityManager2 = base.EntityManager
		Unity.Entities.ComponentType[] local8 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.CameraRequest>()
		local8[0] = componentType

		Unity.Entities.Entity entity = .CreateEntity(local8) //(ComponentType[] types)
		ulong local13 = 0

		Unity.Entities.EntityManager entityManager3 = base.EntityManager

		.SetComponentData<ProjectM.CameraRequest>()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.LocalUserSystem
	System.Void SetTopDownCamera()
		ulong local1 = 0

		Unity.Entities.EntityManager entityManager = base.EntityManager
		Unity.Entities.EntityQuery _CameraRequest = this._CameraRequest

		.DestroyEntity(_CameraRequest) //(EntityQuery entityQuery)
		. = 1

		Unity.Entities.EntityManager entityManager2 = base.EntityManager
		Unity.Entities.ComponentType[] local8 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.CameraRequest>()
		local8[0] = componentType

		Unity.Entities.Entity entity = .CreateEntity(local8) //(ComponentType[] types)
		ulong local13 = 0

		Unity.Entities.EntityManager entityManager3 = base.EntityManager

		.SetComponentData<ProjectM.CameraRequest>()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.LocalUserSystem
	System.Void OnUpdate()
		ulong local2 = 0
		ulong local3 = 0

		this.UpdateCamera()

		System.Boolean isEmptyIgnoreFilter = .IsEmptyIgnoreFilter

		if (isEmptyIgnoreFilter == False)

		    ProjectM.Network.ClientNetworkState singleton = .GetSingleton<ProjectM.Network.ClientNetworkState>()
		    System.Int32 3 = 3

		    Unity.Collections.NativeArray`1<ProjectM.Network.User> nativeArray = .ToComponentDataArray<ProjectM.Network.User>()
		    System.Int32 3 = 3

		    Unity.Collections.NativeArray`1<Unity.Entities.Entity> nativeArray2 = .ToEntityArray()

		    if (constant22 > 0)

		        if ("{il2cpp array field local10->}" == local8)

		            if (constant25 == local8)

		                this.MakeLocalUserAndAssignCamera()

		                Unity.Entities.EntityManager entityManager = base.EntityManager
		                Unity.Entities.EntityQuery _SetLocalUserEventQuery = this._SetLocalUserEventQuery

		                .DestroyEntity(_SetLocalUserEventQuery) //(EntityQuery entityQuery)
		                System.Int64 local20 = 1
		            else
		                local3 += 1
		            endwhile
                    
		            goto INSN_182EF1AC4
                    
		            System.Int64 local22 = 1
		        endif
                
		        throw new System.MissingMethodException()

		        if (local3 != 0)
                    goto INSN_182EF1B47
                endif

		        if (local22 == 0)
                    goto INSN_182EF1B13
                endif
		        System.UInt32 local24 = local22 - 1

		        if ( != 297)
                    goto INSN_182EF1B13
                endif

		        INSN_182EF1B13:
		        throw new System.MissingMethodException()

		        if (constant34 != 0)
                    goto INSN_182EF1B52
                endif
		    endif
            
		    return

		    INSN_182EF1B47:

		    INSN_182EF1B52:



	Generated Pseudocode:

	Declaring Type: ProjectM.LocalUserSystem
	System.Void UpdateCamera()

		System.Boolean boolean = base.HasSingleton<ProjectM.CameraRequest>()

		if (boolean != False)

		    ProjectM.CameraRequest singleton = this.GetSingleton<ProjectM.CameraRequest>()
		    ulong local4 = 0

		    [instruction error - managed method being called is null]

		    if (local4 != 0)

		        if (local4 != 0)

		            if (local4 != 0)

		                if (local4 == 1)
		                endif
                        
		                ProjectM.PrefabCollectionSystem _PrefabCollectionSystem = this._PrefabCollectionSystem

		                Unity.Entities.Entity freeCameraPrefab = _PrefabCollectionSystem.FreeCameraPrefab
		            else
		                ProjectM.PrefabCollectionSystem _PrefabCollectionSystem2 = this._PrefabCollectionSystem

		                Unity.Entities.Entity orbitCameraPrefab = _PrefabCollectionSystem2.OrbitCameraPrefab
		            else
		                ProjectM.PrefabCollectionSystem _PrefabCollectionSystem3 = this._PrefabCollectionSystem

		                Unity.Entities.Entity topDownCameraPrefab = _PrefabCollectionSystem3.TopDownCameraPrefab
		            endif
                    
		        endif
                
		        ulong local16 = 0
		        Unity.Entities.Entity _CameraEntity = this._CameraEntity

		        [instruction error - managed method being called is null]
		        ulong local18 = 0

		        [instruction error - managed method being called is null]

		        [instruction error - managed method being called is null]

		        if (singleton == 0)
                    goto INSN_182EF2731
                endif

		        Unity.Entities.EntityManager entityManager = base.EntityManager

		        Unity.Entities.Entity entity = this.Instantiate()

		        INSN_182EF2731:

		        this.TryUnassignCamera(_CameraEntity) //(Entity lastCamera)
		        this._CameraEntity = entity
		        this._CameraType = 

		        this.TryAssignCameraToLocalUser()
		        ulong local26 = 0

		        System.Int64 workingSet = System.Environment.WorkingSet

		        [instruction error - managed method being called is null]

		        if (workingSet == constant34)
                    goto INSN_182EF2A83
                endif

		        if ( == 3)
                    goto INSN_182EF2882
                endif

		        if ( == 4)
                    goto INSN_182EF2882
                endif

		        if ( != 2)
                    goto INSN_182EF2A83
                endif
		        ulong local29 = 0

		        Unity.Entities.EntityManager entityManager2 = base.EntityManager

		        ProjectM.OrbitCamera componentData = this.GetComponentData<ProjectM.OrbitCamera>(local29) //(Entity entity)
		        System.Single autoRotationSensitivity = componentData.AutoRotationSensitivity

		        Unity.Entities.EntityManager entityManager3 = base.EntityManager

		        T value = this.Value
		          = .

		        this.SetComponentData<Unity.Transforms.Translation>()

		        Unity.Entities.EntityManager entityManager4 = base.EntityManager

		        this.SetComponentData<ProjectM.CameraTarget>()

		        Unity.Entities.Entity value2 = this.Value

		        Unity.Entities.EntityManager entityManager5 = base.EntityManager

		        this.SetComponentData<ProjectM.CameraTarget>()

		        INSN_182EF2882:

		        ProjectM.FreeCameraState component = base.GetComponent<ProjectM.FreeCameraState>()
		        System.Single movementSpeed = component.MovementSpeed
		        System.Single single = component.LastTarget.Position.y
		        Unity.Mathematics.float3 position = component.Target.Position
		        System.Single pitch = component.Current.Pitch
		        System.Boolean local47 =  == 4

		        System.Boolean boolean2 = base.HasComponent<Unity.Transforms.Translation>(_CameraEntity) //(Entity entity)

		        if (boolean2 == False)
                    goto INSN_182EF2A2E
                endif
		        ulong local49 = 0

		        Unity.Entities.EntityManager entityManager6 = base.EntityManager

		        Unity.Transforms.Translation componentData2 = this.GetComponentData<Unity.Transforms.Translation>(local49) //(Entity entity)
		        ulong local52 = 0
		          = componentData2.

		        Unity.Entities.EntityManager entityManager7 = base.EntityManager

		        Unity.Transforms.Rotation componentData3 = this.GetComponentData<Unity.Transforms.Rotation>(local52) //(Entity entity)

		        [instruction error - managed method being called is null]

		        UnityEngine.Vector3 eulerAngles = .eulerAngles
		        System.Single single2 = eulerAngles.z

		        INSN_182EF2A2E:

		        Unity.Entities.EntityManager entityManager8 = base.EntityManager

		        this.SetComponentData<ProjectM.FreeCameraState>()

		        INSN_182EF2A83:

		        Unity.Entities.EntityManager entityManager9 = base.EntityManager

		        System.Boolean boolean3 = this.Exists(_CameraEntity) //(Entity entity)

		        if (boolean3 == False)
                    goto INSN_182EF2AC7
                endif

		        Unity.Entities.EntityManager entityManager10 = base.EntityManager
		        ulong local73 = 0

		        ProjectM.Shared.DestroyUtility.Destroy(entityManager10, _CameraEntity, local73) //(EntityManager entityManager, Entity entity, DestroyDebugReason debugReason)

		        INSN_182EF2AC7:
		        ulong local74 = 0

		        Unity.Entities.EntityManager entityManager11 = base.EntityManager

		        .DestroyEntity(local74) //(EntityQuery entityQuery)

		        System.String string = System.String.Format("Created Camera {0}", local79) //(String format, Object arg0)

		        UnityEngine.Debug.Log(string) //(Object message)
		    endif
            
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.LocalUserSystem
	System.Void MakeLocalUserAndAssignCamera(Unity.Entities.Entity userEntity)
		ulong local2 = 0

		Unity.Entities.EntityManager entityManager = base.EntityManager
		Unity.Entities.ComponentType[] local5 = new Unity.Entities.ComponentType[6]

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'LocalUser' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.op_Implicit(typeFromHandle) //(Type type)
		local5[0] = componentType

		System.Type typeFromHandle2 = System.Type.GetTypeFromHandle({'TileCollisionHistoryElement' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle2) //(Type type)
		local5[1] = componentType2

		System.Type typeFromHandle3 = System.Type.GetTypeFromHandle({'TileGameplayHeightsHistoryElement' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle3) //(Type type)
		local5[2] = componentType3

		System.Type typeFromHandle4 = System.Type.GetTypeFromHandle({'TileCollisionHistoryMetadataElement' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle4) //(Type type)
		local5[3] = componentType4

		System.Type typeFromHandle5 = System.Type.GetTypeFromHandle({'TileDisabledCollisionHistoryElement' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType5 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle5) //(Type type)
		local5[4] = componentType5

		System.Type typeFromHandle6 = System.Type.GetTypeFromHandle({'InputCommandStateHistoryBufferElement' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType6 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle6) //(Type type)
		local5[5] = componentType6
		ulong local31 = 0

		typeFromHandle6..ctor(local5) //(ComponentType[] componentType)

		typeFromHandle6.AddComponents(userEntity, local31) //(Entity entity, ComponentTypes types)
		ulong local33 = 0

		Unity.Entities.EntityManager entityManager2 = base.EntityManager

		Unity.Entities.DynamicBuffer`1<ProjectM.Network.TileCollisionHistoryElement> buffer = .GetBuffer<ProjectM.Network.TileCollisionHistoryElement>(local33) //(Entity entity)

		.ResizeUninitialized(0x493E0) //(Int32 length)
		ulong local37 = 0

		Unity.Entities.EntityManager entityManager3 = base.EntityManager

		Unity.Entities.DynamicBuffer`1<ProjectM.Network.TileGameplayHeightsHistoryElement> buffer2 = .GetBuffer<ProjectM.Network.TileGameplayHeightsHistoryElement>(local37) //(Entity entity)

		.ResizeUninitialized(0x493E0) //(Int32 length)
		ulong local41 = 0

		Unity.Entities.EntityManager entityManager4 = base.EntityManager

		Unity.Entities.DynamicBuffer`1<ProjectM.Network.InputCommandStateHistoryBufferElement> dynamicBuffer = .AddBuffer<ProjectM.Network.InputCommandStateHistoryBufferElement>(local41) //(Entity entity)

		.ResizeUninitialized(120) //(Int32 length)
		ulong local45 = 0

		Unity.Entities.EntityManager entityManager5 = base.EntityManager

		Unity.Entities.DynamicBuffer`1<ProjectM.Network.TileCollisionHistoryMetadataElement> buffer3 = .GetBuffer<ProjectM.Network.TileCollisionHistoryMetadataElement>(local45) //(Entity entity)

		.ResizeUninitialized(120) //(Int32 length)
		ulong local49 = 0

		Unity.Entities.EntityManager entityManager6 = base.EntityManager

		Unity.Entities.DynamicBuffer`1<ProjectM.Network.TileDisabledCollisionHistoryElement> buffer4 = .GetBuffer<ProjectM.Network.TileDisabledCollisionHistoryElement>(local49) //(Entity entity)

		.ResizeUninitialized(0x9C4) //(Int32 length)
		Unity.Entities.Entity _CameraEntity = this._CameraEntity

		this.TryUnassignCamera(_CameraEntity) //(Entity lastCamera)

		this.TryAssignCameraToLocalUser()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.LocalUserSystem
	System.Void TryAssignCameraToLocalUser()

		Unity.Entities.EntityManager entityManager = base.EntityManager
		Unity.Entities.Entity _CameraEntity = this._CameraEntity

		System.Boolean boolean = .Exists(_CameraEntity) //(Entity entity)

		if (boolean != False)
		    Unity.Entities.Entity _CameraEntity2 = this._CameraEntity

		    this.TryUnassignCamera(_CameraEntity2) //(Entity lastCamera)

		    System.Boolean boolean2 = base.HasSingleton<ProjectM.Network.LocalUser>()

		    if (boolean2 != False)
		        Unity.Entities.Entity _CameraEntity3 = this._CameraEntity

		        System.Boolean boolean3 = base.HasComponent<ProjectM.CameraTarget>(_CameraEntity3) //(Entity entity)

		        if (boolean3 != False)

		            Unity.Entities.Entity singletonEntity = .GetSingletonEntity()

		            Unity.Entities.EntityManager entityManager2 = base.EntityManager

		            .SetComponentData<ProjectM.CameraTarget>()

		            Unity.Entities.EntityManager entityManager3 = base.EntityManager

		            System.Boolean boolean4 = .AddComponentData<ProjectM.CameraUser>()
		            ProjectM.CameraType _CameraType = this._CameraType
		        else
		            ProjectM.CameraType _CameraType2 = this._CameraType
		        endif
                

		        System.String string = System.String.Format("Couldn't assign camera {0} to LocalUser", _CameraType2) //(String format, Object arg0)

		        UnityEngine.Debug.Log(string) //(Object message)
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.LocalUserSystem
	System.Void TryUnassignCamera(Unity.Entities.Entity lastCamera)

		Unity.Entities.EntityManager entityManager = base.EntityManager

		System.Boolean boolean = .Exists(lastCamera) //(Entity entity)

		if (boolean != False)

		    Unity.Entities.EntityManager entityManager2 = base.EntityManager

		    System.Boolean boolean2 = .HasComponent<ProjectM.CameraTarget>(lastCamera) //(Entity entity)

		    if (boolean2 != False)

		        Unity.Entities.EntityManager entityManager3 = base.EntityManager

		        ProjectM.CameraTarget componentData = .GetComponentData<ProjectM.CameraTarget>(lastCamera) //(Entity entity)

		        Unity.Entities.EntityManager entityManager4 = base.EntityManager

		        System.Boolean boolean3 = .Exists()

		        if (boolean3 != False)

		            Unity.Entities.EntityManager entityManager5 = base.EntityManager

		            System.Boolean boolean4 = .RemoveComponent<ProjectM.CameraUser>()
		        endif
                
		        return



	Generated Pseudocode:

	Declaring Type: ProjectM.LocalUserSystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.LocalUserSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		Unity.Entities.ComponentType[] local2 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.ClientNetworkState>()
		local2[0] = componentType

		[instruction error - managed method being called is null]
		this._SingletonEntityQuery_ClientNetworkState_17 = constant14
		Unity.Entities.ComponentType[] local5 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.CameraRequest>()
		local5[0] = componentType2

		[instruction error - managed method being called is null]
		this._SingletonEntityQuery_CameraRequest_18 = constant21
		Unity.Entities.ComponentType[] local8 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.LocalUser>()
		local8[0] = componentType3

		[instruction error - managed method being called is null]
		this._SingletonEntityQuery_LocalUser_19 = constant27
		return
		throw new System.NullReferenceException()


