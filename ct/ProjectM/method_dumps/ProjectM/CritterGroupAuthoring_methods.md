Type: CritterGroupAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.CritterGroupAuthoring
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ProjectM.CritterAuthoring critterPrefab = this.CritterPrefab

		System.Boolean boolean = UnityEngine.Object.op_Implicit(critterPrefab) //(Object exists)

		if (boolean != False)
		    ulong local8 = 0

		    Stunlock.Fmod.FmodEventGuid fmodEventGuid = critterPrefab.ToFmodEventGuid()
		    ProjectM.CritterAuthoring critterPrefab2 = this.CritterPrefab
		    System.Int32 int32 = this.MinMaxNumberOfSpawnedCritters.m_Y
		    int32 += 1

		    UnityEngine.GameObject gameObject = critterPrefab2.gameObject

		    ProjectM.PrefabGuidComponent component = gameObject.GetComponent<ProjectM.PrefabGuidComponent>()

		    System.Int32 guidHash = component.GuidHash

		    System.Boolean boolean2 = component.AddComponentData<ProjectM.CritterGroup>(entity, local8) //(Entity entity, T componentData)

		    Unity.Entities.DynamicBuffer`1<ProjectM.CritterDataBuffer> dynamicBuffer = component.AddBuffer<ProjectM.CritterDataBuffer>(entity) //(Entity entity)
		    return
		endif
        

		UnityEngine.GameObject gameObject2 = base.gameObject

		System.String name = gameObject2.name

		System.String string = System.String.Concat("Failed CritterGroupAuthoring Conversion of ", name, ", CritterPrefab was null") //(String str0, String str1, String str2)

		UnityEngine.Debug.LogError(string) //(Object message)
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.CritterGroupAuthoring
	System.Void OnDrawGizmos()

		UnityEngine.Color green = UnityEngine.Color.green

		UnityEngine.Gizmos.set_color()

		UnityEngine.Transform transform = base.transform

		UnityEngine.Vector3 position = this.position

		UnityEngine.Gizmos.DrawWireSphere()

		UnityEngine.Color yellow = UnityEngine.Color.yellow

		UnityEngine.Gizmos.set_color()

		UnityEngine.Transform transform2 = base.transform

		UnityEngine.Vector3 position2 = this.position

		UnityEngine.Gizmos.DrawWireSphere()

		UnityEngine.Color red = UnityEngine.Color.red

		UnityEngine.Gizmos.set_color()

		UnityEngine.Transform transform3 = base.transform

		UnityEngine.Vector3 position3 = this.position

		UnityEngine.Gizmos.DrawWireSphere()

		UnityEngine.Color cyan = UnityEngine.Color.cyan

		UnityEngine.Gizmos.set_color()

		UnityEngine.Transform transform4 = base.transform

		UnityEngine.Vector3 position4 = this.position
		System.Single single = position4.z

		UnityEngine.Gizmos.DrawWireSphere()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.CritterGroupAuthoring
	System.Void .ctor()
		this.MinMaxNumberOfSpawnedCritters = local1
		this.ResetZoneRadius = 20
		this.ActivationZoneRadius = 16
		this.EscapeZoneRadius = 8
		this.SpawnZoneRadius = 4

		base..ctor()
		return


