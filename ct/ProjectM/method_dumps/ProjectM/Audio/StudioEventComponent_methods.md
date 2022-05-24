Type: StudioEventComponent


	Generated Pseudocode:

	Declaring Type: ProjectM.Audio.StudioEventComponent
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)

		UnityEngine.GameObject gameObject = base.gameObject

		ProjectM.PrefabGuidComponent componentInParent = ProjectM.GetComponentUtility.GetComponentInParent<ProjectM.PrefabGuidComponent>(gameObject) //(GameObject gameObject)

		Stunlock.Fmod.FmodEventGuid fmodEventGuid = .ToFmodEventGuid()
		ulong local11 = 0
		ulong local12 = 0
		ulong local14 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(componentInParent, local14) //(Object x, Object y)

		if (boolean != False)

		    System.Int32 guidHash = componentInParent.GuidHash
		endif
        

		System.Boolean boolean2 = .AddComponentData<ProjectM.Audio.StudioEvent>()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Audio.StudioEventComponent
	System.Void OnDrawGizmos()

		UnityEngine.Transform transform = base.transform

		UnityEngine.Vector3 position = .position
		System.Single single = position.z

		UnityEngine.Gizmos.DrawIcon()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Audio.StudioEventComponent
	System.Void .ctor()

		base..ctor()
		return


