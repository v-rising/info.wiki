Type: RagdollDriverComponent


	Generated Pseudocode:

	Declaring Type: ProjectM.RagdollDriverComponent
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ulong local4 = 0

		System.Boolean boolean = .AddComponent<ProjectM.RagdollDriver>(entity) //(Entity entity)

		Unity.Entities.DynamicBuffer`1<ProjectM.RagdollBoneEntityElement> dynamicBuffer = .AddBuffer<ProjectM.RagdollBoneEntityElement>()
		UnityEngine.Transform[] boneTransforms = this.BoneTransforms
		ulong local8 = 0
		System.Int32 length = boneTransforms.Length

		if (local8 < length)
		    UnityEngine.Transform transform = boneTransforms[local8]

		    Unity.Entities.Entity primaryEntity = conversionSystem.GetPrimaryEntity(transform) //(Component component)

		    System.Int32 int32 = .Add(primaryEntity) //(T elem)
		    local8 += 1
		endif
        

		Unity.Entities.DynamicBuffer`1<ProjectM.RagdollBoneTransformElement> dynamicBuffer2 = .AddBuffer<ProjectM.RagdollBoneTransformElement>()

		Unity.Entities.DynamicBuffer`1<ProjectM.RagdollBoneEntityElement> buffer = .GetBuffer<ProjectM.RagdollBoneEntityElement>()

		System.Int32 length2 = .Length

		.ResizeUninitialized(length2) //(Int32 length)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.RagdollDriverComponent
	System.Void .ctor()

		base..ctor()
		return


