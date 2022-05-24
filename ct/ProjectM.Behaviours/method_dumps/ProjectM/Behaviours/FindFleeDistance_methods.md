Type: FindFleeDistance


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.FindFleeDistance
	ProjectM.Behaviours.BehaviourTreeResult Initialize(ProjectM.Behaviours.BehaviourTreeExpansionContext& context, ProjectM.Behaviours.BehaviourTreeJobData& jobData)

		Unity.Mathematics.float3 float3 = .ReadFromBlackboard<Unity.Mathematics.float3>()
		System.Single single = float3.z

		T item = .Item
		  = .

		System.Single single2 = Unity.Mathematics.math.distance()

		Unity.Mathematics.Random random = jobData.GetRandom()
		System.UInt32 local12 = random.state
		System.Single maxDistance = this.MaxDistance
		System.UInt32 local14 = random.state
		ulong local15 = 0
		System.UInt32 local16 = random.state
		System.UInt32 local17 = random.state

		jobData.SetRandom()

		[instruction error - managed method being called is null]

		if (random == 0)

		    if (maxDistance > single2)
		    endif
            
		    single2 = maxDistance
		endif
        
		ProjectM.Behaviours.SharedField`1<System.Single> outRegister = this.OutRegister

		context.WriteToBlackboard<System.Single>(outRegister, local15) //(SharedField`1 register, T value)
		ulong local20 = 0
		return local20


