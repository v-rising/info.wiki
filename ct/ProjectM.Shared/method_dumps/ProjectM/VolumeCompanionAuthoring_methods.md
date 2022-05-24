Type: VolumeCompanionAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.VolumeCompanionAuthoring
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)

		UnityEngine.BoxCollider component = base.GetComponent<UnityEngine.BoxCollider>()

		UnityEngine.SphereCollider component2 = base.GetComponent<UnityEngine.SphereCollider>()
		ulong local7 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(component, local7) //(Object x, Object y)

		if (boolean == False)
		    ulong local10 = 0

		    System.Boolean boolean2 = UnityEngine.Object.op_Inequality(component2, local10) //(Object x, Object y)

		    if (boolean2 == False)
                goto INSN_1827E82AA
            endif

		    UnityEngine.Vector3 center = component2.center
		    ulong local14 = 0
		    System.Single single = center.z

		    [instruction error - managed method being called is null]
		      = single.

		    System.Single radius = component2.radius

		    System.Boolean boolean3 = component2.AddComponentData<ProjectM.VolumeCompanionSphereCollider>(entity, local14) //(Entity entity, T componentData)
		else

		    UnityEngine.Vector3 center2 = component.center
		    System.Single single2 = center2.z

		    [instruction error - managed method being called is null]
		      = single2.

		    UnityEngine.Vector3 size = component.size
		    ulong local25 = 0
		    System.Single single3 = size.z

		    [instruction error - managed method being called is null]
		      = single3.

		    System.Boolean boolean4 = component.AddComponentData<ProjectM.VolumeCompanionBoxCollider>(entity, local25) //(Entity entity, T componentData)
		endif
        

		UnityEngine.Rendering.Volume component3 = base.GetComponent<UnityEngine.Rendering.Volume>()
		ulong local30 = 0

		System.Boolean boolean5 = UnityEngine.Object.op_Inequality(component3, local30) //(Object x, Object y)

		if (boolean5 == False)
            goto INSN_1827E8376
        endif
		ProjectM.VolumeCompanion volumeCompanion = new ProjectM.VolumeCompanion()

		volumeCompanion..ctor()
		System.Single priority = component3.priority
		volumeCompanion.Priority = priority
		System.Single blendDistance = component3.blendDistance
		volumeCompanion.BlendDistance = blendDistance
		System.Single weight = component3.weight
		volumeCompanion.Weight = weight
		UnityEngine.Rendering.VolumeProfile sharedProfile = component3.sharedProfile
		volumeCompanion.Profile = sharedProfile

		UnityEngine.GameObject gameObject = base.gameObject

		System.String name = gameObject.name
		volumeCompanion.Name = name

		Unity.Entities.EntityManagerManagedComponentExtensions.AddComponentData<ProjectM.VolumeCompanion>()

		INSN_1827E8376:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.VolumeCompanionAuthoring
	System.Void .ctor()

		base..ctor()
		return


