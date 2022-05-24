Type: RunGraphJob


	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.UpdateGraphSystemBase/RunGraphJob
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0
		ulong local5 = 0

		System.Boolean isCreated = .IsCreated

		if (isCreated == False)
		    System.Int32 2 = 2
		    ulong local7 = 0
		    System.Int32 4 = 4

		    ..ctor(4, 2) //(Int32 initialCapacity, Allocator allocator)
		    this.CachedTeamsChecked = local7
		endif
        
		Unity.Collections.NativeList`1<Unity.Entities.Entity> cachedTeamsChecked = this.CachedTeamsChecked
		this.TeamChecker._TeamsChecked = cachedTeamsChecked
		Unity.Entities.BufferTypeHandle`1<Stunlock.Sequencer.BlackboardElement> blackboardBufferType = this.BlackboardBufferType

		Unity.Entities.BufferAccessor`1<Stunlock.Sequencer.BlackboardElement> bufferAccessor = .GetBufferAccessor<Stunlock.Sequencer.BlackboardElement>()
		Unity.Entities.BufferTypeHandle`1<Stunlock.Sequencer.GraphProgramElement> graphProgramElementType = this.GraphProgramElementType

		Unity.Entities.BufferAccessor`1<Stunlock.Sequencer.GraphProgramElement> bufferAccessor2 = .GetBufferAccessor<Stunlock.Sequencer.GraphProgramElement>()
		Unity.Entities.BufferTypeHandle`1<Stunlock.Sequencer.GraphEvent> graphEventType = this.GraphEventType

		Unity.Entities.BufferAccessor`1<Stunlock.Sequencer.GraphEvent> bufferAccessor3 = .GetBufferAccessor<Stunlock.Sequencer.GraphEvent>()
		Unity.Entities.BufferTypeHandle`1<Stunlock.Sequencer.EventStateElement> eventStateElementType = this.EventStateElementType

		Unity.Entities.BufferAccessor`1<Stunlock.Sequencer.EventStateElement> bufferAccessor4 = .GetBufferAccessor<Stunlock.Sequencer.EventStateElement>()
		ulong local17 = 0

		System.Int32 count = chunk.Count

		if (count <= 0)
            goto INSN_181D03D23
        endif

		Unity.Entities.DynamicBuffer`1<T> item = chunk.Item

		Unity.Entities.DynamicBuffer`1<T> item2 = chunk.Item

		Unity.Entities.DynamicBuffer`1<T> item3 = chunk.Item

		chunk..ctor()

		Unity.Entities.DynamicBuffer`1<T> item4 = chunk.Item

		Unity.Entities.DynamicBuffer`1<System.Byte> dynamicBuffer = chunk.Reinterpret<System.Byte>()

		Unity.Collections.NativeArray`1<T> nativeArray = chunk.AsNativeArray()

		System.Int32 length = .Length

		if (length <= 0)
            goto INSN_181D03CEC
        endif

		T item5 = .Item
		  = .

		if (constant62 == 2)
            goto INSN_181D03C50
        endif

		if ( == 2)
            goto INSN_181D03CD1
        endif

		T item6 = .Item
		  = .
		  = .

		if (item6 != 1)
            goto INSN_181D03CD1
        endif

		System.Single scaledDuration = .GetScaledDuration()

		System.Single single = UnityEngine.Mathf.Max(3.4028234663852886E+38, 9.999999747378752E-05) //(Single a, Single b)

		.WriteRegister<System.Single>()

		.WriteRegister<System.Single>()

		INSN_181D03C50:

		.WriteRegister<System.Int32>()
		System.Int32 1 = 1

		.WriteRegister<System.Int32>()

		this.RunGraph()

		INSN_181D03CD1:
		local5 += 1

		System.Int32 length2 = .Length

		INSN_181D03CEC:
		local5 += 1

		System.Int32 count2 = chunk.Count

		INSN_181D03D23:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.UpdateGraphSystemBase/RunGraphJob
	System.Void RunGraph(Stunlock.Sequencer.Blackboard& blackboard, Unity.Collections.NativeArray`1<System.Byte> graphBuffer, System.Int32 startIndex)
		ulong local4 = 0

		..ctor()
		ulong local7 = 0

		System.Int32 int32 = local4.Read<System.Int32>()
		int32 += local4

		if (local4 <= 56)
		    int32 += constant8
		    Unity.Entities.Entity localCharacterEntity = this.LocalCharacterEntity

		    ProjectM.Sequencer.Node_LocalPlayerEntity.Function(local4, blackboard, localCharacterEntity) //(GraphReader& graphReader, Blackboard& blackboard, Entity localCharacterEntity)
		    Unity.Entities.Entity cameraTargetEntity = this.CameraTargetEntity

		    ProjectM.Sequencer.Node_CameraTargetEntity.Function(local4, blackboard, cameraTargetEntity) //(GraphReader& graphReader, Blackboard& blackboard, Entity cameraTargetEntity)
		    System.Single single = this.MousePosition.z

		    ProjectM.Sequencer.Node_MousePosition.Function()

		    ProjectM.Sequencer.Node_Add.Function(local4, blackboard) //(GraphReader& graphReader, Blackboard& blackboard)

		    ProjectM.Sequencer.Node_Subtract.Function(local4, blackboard) //(GraphReader& graphReader, Blackboard& blackboard)

		    ProjectM.Sequencer.Node_Multiply.Function(local4, blackboard) //(GraphReader& graphReader, Blackboard& blackboard)

		    ProjectM.Sequencer.Node_Divide.Function(local4, blackboard) //(GraphReader& graphReader, Blackboard& blackboard)

		    ProjectM.Sequencer.Node_Invert.Function(local4, blackboard) //(GraphReader& graphReader, Blackboard& blackboard)

		    ProjectM.Sequencer.Node_Abs.Function(local4, blackboard) //(GraphReader& graphReader, Blackboard& blackboard)

		    ProjectM.Sequencer.Node_Lerp.Function(local4, blackboard) //(GraphReader& graphReader, Blackboard& blackboard)

		    ProjectM.Sequencer.Node_RotateVector.Function(local4, blackboard) //(GraphReader& graphReader, Blackboard& blackboard)

		    ProjectM.Sequencer.Node_Min.Function(local4, blackboard) //(GraphReader& graphReader, Blackboard& blackboard)

		    ProjectM.Sequencer.Node_Max.Function(local4, blackboard) //(GraphReader& graphReader, Blackboard& blackboard)

		    ProjectM.Sequencer.Node_Split.Function(local4, blackboard) //(GraphReader& graphReader, Blackboard& blackboard)

		    ProjectM.Sequencer.Node_Combine.Function(local4, blackboard) //(GraphReader& graphReader, Blackboard& blackboard)

		    ProjectM.Sequencer.Node_Length.Function(local4, blackboard) //(GraphReader& graphReader, Blackboard& blackboard)

		    ProjectM.Sequencer.Node_Normalize.Function(local4, blackboard) //(GraphReader& graphReader, Blackboard& blackboard)

		    ProjectM.Sequencer.Node_DirectionToQuaternion.Function(local4, blackboard) //(GraphReader& graphReader, Blackboard& blackboard)

		    ProjectM.Sequencer.Node_QuaternionToDirection.Function(local4, blackboard) //(GraphReader& graphReader, Blackboard& blackboard)

		    ProjectM.Sequencer.Node_EulerToQuaternion.Function(local4, blackboard) //(GraphReader& graphReader, Blackboard& blackboard)

		    ProjectM.Sequencer.Node_AxisAngleToQuaternion.Function(local4, blackboard) //(GraphReader& graphReader, Blackboard& blackboard)

		    ProjectM.Sequencer.Node_FloatToInt.Function(local4, blackboard) //(GraphReader& graphReader, Blackboard& blackboard)

		    ProjectM.Sequencer.Node_IntToFloat.Function(local4, blackboard) //(GraphReader& graphReader, Blackboard& blackboard)
		    ulong local36 = 0

		    ProjectM.Sequencer.Node_LookRotation.Function(local4, blackboard) //(GraphReader& graphReader, Blackboard& blackboard)

		    ProjectM.Sequencer.Node_HealthFromEntity.Function(local4, blackboard, local36) //(GraphReader& graphReader, Blackboard& blackboard, ComponentDataFromEntity`1 getHealth)
		    ulong local41 = 0

		    ProjectM.Sequencer.Node_TranslationFromEntity.Function(local4, blackboard, local36) //(GraphReader& graphReader, Blackboard& blackboard, ComponentDataFromEntity`1 getLocalToWorld)

		    ProjectM.Sequencer.Node_LifeTimeFromEntity.Function(local4, blackboard, local36, local41) //(GraphReader& graphReader, Blackboard& blackboard, ComponentDataFromEntity`1 getAge, ComponentDataFromEntity`1 getLifeTime)
		    Unity.Collections.NativeList`1<Unity.Transforms.LocalToWorld> boneResults = this.BoneResults
		    Unity.Collections.NativeList`1<ProjectM.Hybrid.BoneRequest> boneRequests = this.BoneRequests

		    ProjectM.Sequencer.Node_BoneFromEntity.Function()
		    Unity.Collections.NativeList`1<Unity.Transforms.LocalToWorld> boneResults2 = this.BoneResults
		    Unity.Collections.NativeList`1<ProjectM.Hybrid.BoneRequest> boneRequests2 = this.BoneRequests

		    ProjectM.Sequencer.Node_BoneFromEntityAndType.Function()

		    ProjectM.Sequencer.Node_ModelScaleFromEntity.Function()

		    ProjectM.Sequencer.Node_TeamFromEntity.Function()
		    Unity.Entities.Entity localCharacterEntity2 = this.LocalCharacterEntity

		    ProjectM.Sequencer.Node_IsLocalPlayerFromEntity.Function(local4, blackboard, localCharacterEntity2) //(GraphReader& graphReader, Blackboard& blackboard, Entity localCharacter)

		    ProjectM.Sequencer.Node_GetHUDHeightFromEntity.Function()
		      = this.

		    ProjectM.Sequencer.Node_GetFuelFromEntity.Function()

		    if (local4 == 56)

		        ProjectM.Sequencer.Node_GetAlliesFromEntity.Function()
		        ProjectM.CurveCollection curveCollection = this.CurveCollection

		        ProjectM.Sequencer.Node_EvaluateCurve.Function(local4, blackboard, curveCollection) //(GraphReader& graphReader, Blackboard& blackboard, CurveCollection curveCollection)

		        ProjectM.Sequencer.Node_EvaluateThrowPosition.Function(local4, blackboard) //(GraphReader& graphReader, Blackboard& blackboard)

		        ProjectM.Sequencer.Node_Compare.Function(local4, blackboard) //(GraphReader& graphReader, Blackboard& blackboard)

		        ProjectM.Sequencer.Node_Selector.Function(local4, blackboard) //(GraphReader& graphReader, Blackboard& blackboard)

		        ProjectM.Sequencer.Node_NOT.Function(local4, blackboard) //(GraphReader& graphReader, Blackboard& blackboard)

		        ProjectM.Sequencer.Node_AND.Function(local4, blackboard) //(GraphReader& graphReader, Blackboard& blackboard)

		        ProjectM.Sequencer.Node_OR.Function(local4, blackboard) //(GraphReader& graphReader, Blackboard& blackboard)

		        ProjectM.Sequencer.Node_XOR.Function(local4, blackboard) //(GraphReader& graphReader, Blackboard& blackboard)

		        ProjectM.Sequencer.Node_NAND.Function(local4, blackboard) //(GraphReader& graphReader, Blackboard& blackboard)

		        ProjectM.Sequencer.Node_CopyBlackboardValue.Function(local4, blackboard) //(GraphReader& graphReader, Blackboard& blackboard)

		        ProjectM.Sequencer.Node_Int.Function(local4, blackboard) //(GraphReader& graphReader, Blackboard& blackboard)

		        ProjectM.Sequencer.Node_Int2.Function(local4, blackboard) //(GraphReader& graphReader, Blackboard& blackboard)

		        ProjectM.Sequencer.Node_Int3.Function(local4, blackboard) //(GraphReader& graphReader, Blackboard& blackboard)

		        ProjectM.Sequencer.Node_Int4.Function(local4, blackboard) //(GraphReader& graphReader, Blackboard& blackboard)

		        ProjectM.Sequencer.Node_Float.Function(local4, blackboard) //(GraphReader& graphReader, Blackboard& blackboard)

		        ProjectM.Sequencer.Node_Float2.Function(local4, blackboard) //(GraphReader& graphReader, Blackboard& blackboard)

		        ProjectM.Sequencer.Node_Float3.Function(local4, blackboard) //(GraphReader& graphReader, Blackboard& blackboard)

		        ProjectM.Sequencer.Node_Float4.Function(local4, blackboard) //(GraphReader& graphReader, Blackboard& blackboard)

		        ProjectM.Sequencer.Node_Quaternion.Function(local4, blackboard) //(GraphReader& graphReader, Blackboard& blackboard)

		        ProjectM.Sequencer.Node_Bone.Function(local4, blackboard) //(GraphReader& graphReader, Blackboard& blackboard)
		    endif
            

		    if (int32 != 0x7FFFFFFF)
                goto INSN_181D0454F
            endif
		    return

		    INSN_181D0454F:
		    System.NotImplementedException notImplementedException = new System.NotImplementedException()

		    notImplementedException..ctor()


