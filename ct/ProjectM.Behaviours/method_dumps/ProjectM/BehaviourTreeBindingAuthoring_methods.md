Type: BehaviourTreeBindingAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.BehaviourTreeBindingAuthoring
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ProjectM.Behaviours.BehaviourTreeComponent behaviourTree = this.BehaviourTree

		ProjectM.PrefabGuidComponent component = behaviourTree.GetComponent<ProjectM.PrefabGuidComponent>()

		System.Int32 guidHash = component.GuidHash

		System.Boolean boolean = .AddComponentData<ProjectM.Behaviours.BehaviourTreeBinding>()

		System.Boolean boolean2 = .AddComponent<ProjectM.Behaviours.BehaviourTreeInstance>(entity) //(Entity entity)

		Unity.Entities.DynamicBuffer`1<ProjectM.Behaviours.BehaviourTreeNodeInstanceElement> dynamicBuffer = .AddBuffer<ProjectM.Behaviours.BehaviourTreeNodeInstanceElement>()

		Unity.Entities.DynamicBuffer`1<Stunlock.Sequencer.BlackboardElement> dynamicBuffer2 = .AddBuffer<Stunlock.Sequencer.BlackboardElement>()

		System.Boolean boolean3 = .AddComponent<ProjectM.Behaviours.BehaviourTreeState>(entity) //(Entity entity)

		System.Boolean boolean4 = .AddComponentData<ProjectM.Behaviours.BehaviourTreeStateMetadata>()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.BehaviourTreeBindingAuthoring
	System.Void .ctor()

		base..ctor()
		return


