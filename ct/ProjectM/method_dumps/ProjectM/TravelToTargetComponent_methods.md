Type: TravelToTargetComponent


	Generated Pseudocode:

	Declaring Type: ProjectM.TravelToTargetComponent
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ulong local4 = 0
		ProjectM.CurveReference curve = this.Curve
		ulong local7 = 0

		UnityEngine.Vector3 down = UnityEngine.Vector3.down
		System.Single single = down.z

		UnityEngine.Quaternion quaternion = UnityEngine.Quaternion.Euler()

		[instruction error - managed method being called is null]
		ulong local14 = 0

		[instruction error - managed method being called is null]
		ulong local16 = 0

		[instruction error - managed method being called is null]
		  = .
		ulong local25 = 0

		System.Boolean boolean = .AddComponentData<ProjectM.TravelToTarget>(entity, local16) //(Entity entity, T componentData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.TravelToTargetComponent
	System.Void GetRequiredNetworked(ProjectM.SyncedCollection syncedCollection)

		syncedCollection.Include<ProjectM.TravelToTarget>(this) //(StunlockBehaviour componentSource)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.TravelToTargetComponent
	System.Void .ctor()

		base..ctor()
		return


