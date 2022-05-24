Type: MoodVolumeComponent


	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.MoodVolumeComponent
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ProjectM.Presentation.MoodAssetRef moodAssetRef = new ProjectM.Presentation.MoodAssetRef()

		moodAssetRef..ctor()
		ProjectM.MoodSetting mood = this.Mood
		moodAssetRef.Mood = mood

		Unity.Entities.EntityManagerManagedComponentExtensions.AddComponentData<ProjectM.Presentation.MoodAssetRef>()
		ulong local7 = 0

		if (this.MoodColliderType != local7)
		    System.Single single = this.BoxSize.z

		    [instruction error - managed method being called is null]
		    System.Single fadeDistance = this.FadeDistance
		    ulong local11 = 0
		      = single.

		    System.Single single2 = UnityEngine.Mathf.Max(fadeDistance, local11) //(Single a, Single b)
		    single = single2

		    System.Boolean boolean = .AddComponentData<ProjectM.Presentation.MoodColliderBox>()
		    return
		endif
        
		System.Single fadeDistance2 = this.FadeDistance
		ulong local15 = 0

		System.Single single3 = UnityEngine.Mathf.Max(fadeDistance2, local15) //(Single a, Single b)

		System.Boolean boolean2 = .AddComponentData<ProjectM.Presentation.MoodColliderSphere>(entity, local7) //(Entity entity, T componentData)
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.MoodVolumeComponent
	System.Void OnDrawGizmos()
		ulong local1 = 0

		[instruction error - managed method being called is null]

		UnityEngine.Transform transform = base.transform

		UnityEngine.Matrix4x4 localToWorldMatrix = this.localToWorldMatrix

		UnityEngine.Gizmos.set_matrix()
		ulong local13 = 0

		if (this.MoodColliderType != local13)

		    UnityEngine.Gizmos.color = local1

		    UnityEngine.Vector3 zero = UnityEngine.Vector3.zero
		    System.Single single = this.BoxSize.z
		    System.Single single2 = zero.z

		    UnityEngine.Gizmos.DrawWireCube()

		    UnityEngine.Gizmos.color = local1

		    UnityEngine.Vector3 zero2 = UnityEngine.Vector3.zero
		    System.Single single3 = zero2.z
		    System.Single single4 = this.BoxSize.z

		    UnityEngine.Vector3 one = UnityEngine.Vector3.one
		    System.Single single5 = one.z

		    UnityEngine.Gizmos.DrawWireCube()
		else

		    UnityEngine.Gizmos.color = local1

		    UnityEngine.Vector3 zero3 = UnityEngine.Vector3.zero
		    System.Single single6 = zero3.z

		    UnityEngine.Gizmos.DrawWireSphere()

		    UnityEngine.Gizmos.color = local1

		    UnityEngine.Vector3 zero4 = UnityEngine.Vector3.zero
		    System.Single single7 = zero4.z

		    UnityEngine.Gizmos.DrawWireSphere()
		endif
        

		UnityEngine.Vector3 zero5 = UnityEngine.Vector3.zero
		System.Single single8 = zero5.z

		UnityEngine.Gizmos.DrawIcon()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.MoodVolumeComponent
	System.Void .ctor()
		this.SphereRadius = 5

		UnityEngine.Vector3 one = UnityEngine.Vector3.one
		System.Single single = one.z
		this.BoxSize.z = single
		this.FadeDistance = 1

		base..ctor()
		return


