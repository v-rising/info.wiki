Type: BehaviourTreeComponent


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.BehaviourTreeComponent
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ulong local4 = 0
		Stunlock.Sequencer.BlackboardBuilder blackboardBuilder = new Stunlock.Sequencer.BlackboardBuilder()

		blackboardBuilder..ctor()

		ProjectM.Behaviours.BehaviourTreeNodeAuthoring behaviourTreeNodeAuthoring = this.BuildTree(conversionSystem) //(GameObjectConversionSystem conversionSystem)
		ProjectM.Behaviours.BehaviourTreeBlobBuilder behaviourTreeBlobBuilder = new ProjectM.Behaviours.BehaviourTreeBlobBuilder()
		System.Collections.Generic.List`1<ProjectM.Behaviours.BehaviourTreeBlobBuilder/NodeData> list = new System.Collections.Generic.List`1<ProjectM.Behaviours.BehaviourTreeBlobBuilder/NodeData>()

		list..ctor()
		behaviourTreeBlobBuilder.Nodes = list

		behaviourTreeBlobBuilder..ctor()
		ulong local11 = 0

		System.UInt16 uInt16 = behaviourTreeNodeAuthoring.Convert(behaviourTreeBlobBuilder, blackboardBuilder, {'65535' (constant value of type System.UInt16)}) //(BehaviourTreeBlobBuilder builder, BlackboardBuilder blackboardBuilder, UInt16 parentIndex)
		System.Boolean local13 = uInt16 == constant28

		UnityEngine.Debug.Assert(local13) //(Boolean condition)

		Unity.Entities.BlobAssetReference`1<ProjectM.Behaviours.BehaviourTreeBlob> blobAssetReference = behaviourTreeBlobBuilder.CreateBlobAsset()

		System.Boolean boolean = .AddComponentData<ProjectM.Behaviours.BehaviourTree>()

		Unity.Entities.DynamicBuffer`1<ProjectM.Behaviours.BehaviourTreeBlackboardEntityFieldElement> dynamicBuffer = .AddBuffer<ProjectM.Behaviours.BehaviourTreeBlackboardEntityFieldElement>()

		Stunlock.Sequencer.BlackboardRegister[] blackboardRegisters = blackboardBuilder.BlackboardRegisters
		System.Int32 length = blackboardRegisters.Length

		if (local11 < length)
		    System.Int32 0 = 0

		    if ("{il2cpp array field local21->}" == 10)
		        Stunlock.Sequencer.BlackboardRegister blackboardRegister = blackboardRegisters[]

		        System.Int32 registerIndex = blackboardBuilder.GetRegisterIndex(local11) //(String guid)

		        System.Int32 int32 = .Add(registerIndex) //(T elem)
		    endif
            
		    local11 += 1
		endif
        
		System.Int32 _RegisterSize = blackboardBuilder._RegisterSize
		_RegisterSize += 1

		System.Boolean boolean2 = .AddComponentData<ProjectM.Behaviours.BehaviourTreeBlackboardSize>()
		ProjectM.WorldType[] local29 = new ProjectM.WorldType[1]
		local29[0] = 2

		ProjectM.ConversionUtilities.StripEntityFromWorldsExcept()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.BehaviourTreeComponent
	System.Void .ctor()

		base..ctor()
		return


