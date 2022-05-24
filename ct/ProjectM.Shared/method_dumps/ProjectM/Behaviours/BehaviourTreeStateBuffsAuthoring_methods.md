Type: BehaviourTreeStateBuffsAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.BehaviourTreeStateBuffsAuthoring
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ulong local4 = 0

		Unity.Entities.DynamicBuffer`1<ProjectM.Behaviours.BehaviourTreeStateBuffsBuffer> dynamicBuffer = .AddBuffer<ProjectM.Behaviours.BehaviourTreeStateBuffsBuffer>()
		ProjectM.Behaviours.BehaviourTreeStateBuffsAuthoring/Entry[] entries = this.Entries
		System.Int32 length = entries.Length

		if (local4 < length)
		    local4 += 2
		    local4 += local4

		    System.Boolean boolean = UnityEngine.Object.op_Equality()

		    if (boolean == False)

		        [instruction error - managed method being called is null]

		        System.Int32 int32 = .Add()
		    endif
            
		    local4 += 1
		endif
        

		Unity.Entities.DynamicBuffer`1<ProjectM.Behaviours.BehaviourTreeStateActiveBuffsBuffer> dynamicBuffer2 = .AddBuffer<ProjectM.Behaviours.BehaviourTreeStateActiveBuffsBuffer>()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.BehaviourTreeStateBuffsAuthoring
	System.Void .ctor()

		base..ctor()
		return


