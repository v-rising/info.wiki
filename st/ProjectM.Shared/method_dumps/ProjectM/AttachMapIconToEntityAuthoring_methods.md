Type: AttachMapIconToEntityAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.AttachMapIconToEntityAuthoring
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ProjectM.MapIconAuthoring mapIconPrefab = this.MapIconPrefab

		ProjectM.AttachMapIconToEntityAuthoring.Convert(mapIconPrefab, entity, dstManager, conversionSystem) //(MapIconAuthoring mapIconPrefab, Entity entity, EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AttachMapIconToEntityAuthoring
	static System.Void Convert(ProjectM.MapIconAuthoring mapIconPrefab, Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ulong local4 = 0
		ulong local6 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(mapIconPrefab, local6) //(Object x, Object y)

		if (boolean == False)

		    System.Boolean boolean2 = mapIconPrefab.HasComponent<ProjectM.AttachMapIconsToEntity>(entity) //(Entity entity)

		    if (boolean2 == False)

		        Unity.Entities.DynamicBuffer`1<ProjectM.AttachMapIconsToEntity> dynamicBuffer = mapIconPrefab.AddBuffer<ProjectM.AttachMapIconsToEntity>(entity) //(Entity entity)
		    else

		        Unity.Entities.DynamicBuffer`1<ProjectM.AttachMapIconsToEntity> buffer = mapIconPrefab.GetBuffer<ProjectM.AttachMapIconsToEntity>(entity) //(Entity entity)
		    endif
            

		    ProjectM.PrefabGuidComponent component = mapIconPrefab.GetComponent<ProjectM.PrefabGuidComponent>()

		    System.Int32 guidHash = component.GuidHash

		    System.Int32 length = component.Length
		    System.Int32 local15 = length + 1

		    System.Int32 int32 = component.Add(guidHash) //(T elem)

		    System.Boolean boolean3 = component.HasComponent<ProjectM.MapIconPerUserData>(entity) //(Entity entity)

		    if (boolean3 != False)
                goto INSN_180FB25E5
            endif

		    Unity.Entities.DynamicBuffer`1<ProjectM.MapIconPerUserData> dynamicBuffer2 = component.AddBuffer<ProjectM.MapIconPerUserData>(entity) //(Entity entity)

		    INSN_180FB25E5:

		    Unity.Entities.DynamicBuffer`1<ProjectM.MapIconPerUserData> buffer2 = component.GetBuffer<ProjectM.MapIconPerUserData>(entity) //(Entity entity)

		    component.ResizeUninitialized(local15) //(Int32 length)

		    Unity.Collections.NativeArray`1<T> nativeArray = component.AsNativeArray()

		    SLSNativeArrayExtensions.Clear<ProjectM.MapIconPerUserData>()

		    ProjectM.Network.NetworkedComponent component2 = mapIconPrefab.GetComponent<ProjectM.Network.NetworkedComponent>()
		    ulong local23 = 0

		    System.Boolean boolean4 = UnityEngine.Object.op_Inequality(component2, local23) //(Object x, Object y)

		    if (boolean4 != False)
                goto INSN_180FB26A0
            endif

		    System.Boolean boolean5 = component2.AddComponent<ProjectM.MapIcon_Client>(entity) //(Entity entity)
		endif
        
		return

		INSN_180FB26A0:

		System.Boolean boolean6 = mapIconPrefab.AddComponent<ProjectM.MapIcon_Server>(local6) //(Entity entity)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.AttachMapIconToEntityAuthoring
	System.Void .ctor()

		base..ctor()
		return


