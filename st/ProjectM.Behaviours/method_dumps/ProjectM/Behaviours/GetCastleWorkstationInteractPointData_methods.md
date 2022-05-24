Type: GetCastleWorkstationInteractPointData


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.GetCastleWorkstationInteractPointData
	ProjectM.Behaviours.BehaviourTreeResult Initialize(ProjectM.Behaviours.BehaviourTreeExpansionContext& context, ProjectM.Behaviours.BehaviourTreeJobData& jobData)

		if (constant2 == 0)
		endif
        

		Unity.Entities.Entity entity = context.ReadFromBlackboard<Unity.Entities.Entity>()

		System.Boolean boolean = .HasComponent(entity) //(Entity entity)

		if (boolean == False)
            goto INSN_180CE840C
        endif

		System.Boolean boolean2 = .HasComponent(entity) //(Entity entity)

		if (boolean2 == False)
            goto INSN_180CE840C
        endif

		T item = .Item
		  = .
		  = .
		  = .

		T item2 = .Item
		  = .
		  = .
		  = .

		Unity.Mathematics.float4x4 float4x4 = Unity.Mathematics.math.mul()
		ProjectM.Behaviours.SharedField`1<Unity.Mathematics.float3> positionRegister = this.PositionRegister
		Unity.Mathematics.float4 float4 = float4x4.c1
		Unity.Mathematics.float4 float42 = float4x4.c1
		Unity.Mathematics.float4 float43 = float4x4.c3

		Unity.Mathematics.float3 position = MathExtensions.GetPosition()
		System.Int32 local25 = positionRegister.BlackboardIndex
		System.Single single = position.z

		context.WriteToBlackboard<Unity.Mathematics.float3>()
		ProjectM.Behaviours.SharedField`1<Unity.Mathematics.quaternion> rotationRegister = this.RotationRegister

		Unity.Mathematics.quaternion rotation = MathExtensions.GetRotation()
		System.Int32 local30 = rotationRegister.BlackboardIndex

		context.WriteToBlackboard<Unity.Mathematics.quaternion>()

		INSN_180CE840C:
		return 1


