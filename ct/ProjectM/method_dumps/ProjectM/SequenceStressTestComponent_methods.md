Type: SequenceStressTestComponent


	Generated Pseudocode:

	Declaring Type: ProjectM.SequenceStressTestComponent
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)

		UnityEngine.GameObject gameObject = base.gameObject

		System.String name = gameObject.name

		Unity.Collections.FixedString128 fixedString128 = Unity.Collections.FixedString128.op_Implicit()
		  = fixedString128.
		System.Byte byte0014 = fixedString128.bytes.offset0016.byte0014
		System.Byte byte00142 = fixedString128.bytes.offset0032.byte0014
		System.Byte byte00143 = fixedString128.bytes.offset0048.byte0014
		System.Byte byte00144 = fixedString128.bytes.offset0064.byte0014
		System.Byte byte00145 = fixedString128.bytes.offset0080.byte0014
		System.Byte byte00146 = fixedString128.bytes.offset0096.byte0014

		System.Boolean boolean = .AddComponentData<ProjectM.SequenceStressTest>()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.SequenceStressTestComponent
	System.Void .ctor()

		base..ctor()
		return


