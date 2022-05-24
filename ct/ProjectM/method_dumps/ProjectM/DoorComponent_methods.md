Type: DoorComponent


	Generated Pseudocode:

	Declaring Type: ProjectM.DoorComponent
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		System.Int32 88 = 88
		ulong local5 = 0
		UnityEngine.GameObject openDoorLeft = this.OpenDoorLeft

		Unity.Entities.Entity primaryEntity = conversionSystem.GetPrimaryEntity(openDoorLeft) //(Object uobject)
		UnityEngine.GameObject openDoorRight = this.OpenDoorRight

		Unity.Entities.Entity primaryEntity2 = conversionSystem.GetPrimaryEntity(openDoorRight) //(Object uobject)
		UnityEngine.GameObject closedDoor = this.ClosedDoor

		Unity.Entities.Entity primaryEntity3 = conversionSystem.GetPrimaryEntity(closedDoor) //(Object uobject)
		ProjectM.Sequencer.SequenceField openLeftDoorSequenceField = this.OpenLeftDoorSequenceField

		ProjectM.SequenceGUID sequenceGUID = openLeftDoorSequenceField.Convert(this, conversionSystem) //(Object creator, GameObjectConversionSystem conversionSystem)
		ProjectM.Sequencer.SequenceField closeLeftDoorSequenceField = this.CloseLeftDoorSequenceField

		ProjectM.SequenceGUID sequenceGUID2 = closeLeftDoorSequenceField.Convert(this, conversionSystem) //(Object creator, GameObjectConversionSystem conversionSystem)
		ProjectM.Sequencer.SequenceField openRightDoorSequenceField = this.OpenRightDoorSequenceField

		ProjectM.SequenceGUID sequenceGUID3 = openRightDoorSequenceField.Convert(this, conversionSystem) //(Object creator, GameObjectConversionSystem conversionSystem)
		ProjectM.Sequencer.SequenceField closeRightDoorSequenceField = this.CloseRightDoorSequenceField

		ProjectM.SequenceGUID sequenceGUID4 = closeRightDoorSequenceField.Convert(this, conversionSystem) //(Object creator, GameObjectConversionSystem conversionSystem)
		ulong local28 = 0

		[instruction error - managed method being called is null]

		System.Boolean boolean = local28.AddComponentData<ProjectM.Door>()

		Unity.Entities.DynamicBuffer`1<ProjectM.DoorChildren> dynamicBuffer = local28.AddBuffer<ProjectM.DoorChildren>(entity) //(Entity entity)
		UnityEngine.GameObject openDoorLeft2 = this.OpenDoorLeft

		UnityEngine.Transform[] componentsInChildren = openDoorLeft2.GetComponentsInChildren<UnityEngine.Transform>()
		ulong local38 = 0
		System.Int32 length = componentsInChildren.Length

		if (local38 < length)
		    UnityEngine.Transform transform = componentsInChildren[local38]

		    Unity.Entities.Entity primaryEntity4 = conversionSystem.GetPrimaryEntity(transform) //(Component component)

		    System.Int32 int32 = .Add(primaryEntity4) //(T elem)
		    local38 += 1
		endif
        

		Unity.Entities.DynamicBuffer`1<ProjectM.DoorChildren> dynamicBuffer2 = length.AddBuffer<ProjectM.DoorChildren>()
		UnityEngine.GameObject openDoorRight2 = this.OpenDoorRight

		UnityEngine.Transform[] componentsInChildren2 = openDoorRight2.GetComponentsInChildren<UnityEngine.Transform>()
		System.Int32 length2 = componentsInChildren2.Length

		if (local38 >= length2)
            goto INSN_18243617C
        endif
		UnityEngine.Transform transform2 = componentsInChildren2[local38]

		Unity.Entities.Entity primaryEntity5 = conversionSystem.GetPrimaryEntity(transform2) //(Component component)

		System.Int32 int322 = .Add(primaryEntity5) //(T elem)
		local38 += 1

		INSN_18243617C:

		Unity.Entities.DynamicBuffer`1<ProjectM.DoorChildren> dynamicBuffer3 = .AddBuffer<ProjectM.DoorChildren>(primaryEntity5) //(Entity entity)
		UnityEngine.GameObject closedDoor2 = this.ClosedDoor

		UnityEngine.Transform[] componentsInChildren3 = closedDoor2.GetComponentsInChildren<UnityEngine.Transform>()
		System.Int32 length3 = componentsInChildren3.Length

		if (local38 >= length3)
            goto INSN_1824361FA
        endif
		UnityEngine.Transform transform3 = componentsInChildren3[local38]

		Unity.Entities.Entity primaryEntity6 = conversionSystem.GetPrimaryEntity(transform3) //(Component component)

		System.Int32 int323 = .Add(primaryEntity6) //(T elem)
		local38 += 1

		INSN_1824361FA:
		return
		throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: ProjectM.DoorComponent
	System.Void GetRequiredNetworked(ProjectM.SyncedCollection syncedCollection)

		syncedCollection.Include<ProjectM.Door>(this) //(StunlockBehaviour componentSource)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.DoorComponent
	System.Void .ctor()
		this.CanBeOpenedByServant = True

		base..ctor()
		return


