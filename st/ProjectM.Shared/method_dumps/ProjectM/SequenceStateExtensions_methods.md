Type: SequenceStateExtensions


	Generated Pseudocode:

	Declaring Type: ProjectM.SequenceStateExtensions
	static System.Void SetBlackboardInput(ProjectM.SequenceState sequenceInstance, ProjectM.Scripting.ClientGameManager game, Unity.Collections.FixedString64& blackboardName, T value)
		ulong local4 = 0
		ulong local5 = 0

		Stunlock.Sequencer.SequenceInput local6 = game.GetComponent<Stunlock.Sequencer.SequenceInput>()

		if (local6 != 0)

		    Stunlock.Sequencer.BlackboardElement local7 = game.GetComponent<Stunlock.Sequencer.SequenceInput>()

		    if (local7 != 0)

		        Stunlock.Sequencer.SequenceInput local8 = game.GetComponent<Stunlock.Sequencer.SequenceInput>()

		        Stunlock.Sequencer.SequenceInputBlob local9 = game.Value

		        if ( > local5)

		            Stunlock.Sequencer.SequenceInputElement local10 = local9.Item
		            ulong local11 = 0
		              = blackboardName.
		            System.Byte local12 = blackboardName.bytes.offset0016.byte0014
		            System.Byte local13 = blackboardName.bytes.offset0032.byte0014

		            System.Int32 local14 = local10.CompareTo(local5) //(FixedString64 other)

		            if (local14 == 0)
                        goto INSN_1805609BC
                    endif
		            local5 += 1
		        endif
                
		        return

		        INSN_1805609BC:

		        Stunlock.Sequencer.SequenceInputElement local15 = .Item
		        System.Int32 local16 = local15.Index

		        Unity.Entities.DynamicBuffer`1<Stunlock.Sequencer.BlackboardElement> local17 = .GetBuffer<Stunlock.Sequencer.BlackboardElement>()

		        Unity.Entities.DynamicBuffer`1<System.Byte> local18 = .Reinterpret<System.Byte>()

		        Unity.Collections.NativeArray`1<T> local19 = .AsNativeArray()
		        ulong local20 = 0

		        ..ctor()



	Generated Pseudocode:

	Declaring Type: ProjectM.SequenceStateExtensions
	static System.Void SetBlackboardInput(ProjectM.SequenceState sequenceInstance, Unity.Entities.EntityManager entityManager, Unity.Collections.FixedString64& blackboardName, T value)

		System.Boolean boolean = .HasComponent<Stunlock.Sequencer.SequenceInput>()

		if (boolean != False)

		    System.Boolean boolean2 = .HasComponent<Stunlock.Sequencer.BlackboardElement>()

		    if (boolean2 != False)

		        Stunlock.Sequencer.SequenceInput componentData = .GetComponentData<Stunlock.Sequencer.SequenceInput>()

		        Stunlock.Sequencer.SequenceInputBlob value = .Value

		        Unity.Entities.DynamicBuffer`1<Stunlock.Sequencer.BlackboardElement> buffer = .GetBuffer<Stunlock.Sequencer.BlackboardElement>()
		        return
		    endif
            

		    System.Boolean boolean3 = .HasComponent<Stunlock.Sequencer.DefaultBlackboardValueElement>()

		    if (boolean3 == False)
                goto INSN_1805604C4
            endif

		    Unity.Entities.DynamicBuffer`1<Stunlock.Sequencer.DefaultBlackboardValueElement> buffer2 = .GetBuffer<Stunlock.Sequencer.DefaultBlackboardValueElement>()

		    INSN_1805604C4:
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.SequenceStateExtensions
	static System.Void SetBlackboardDefaultValue(ProjectM.SequenceState sequenceInstance, Unity.Entities.DynamicBuffer`1<Stunlock.Sequencer.DefaultBlackboardValueElement> defaultValues, Unity.Collections.FixedString64& blackboardName, T value)

		if (constant1 == 0)
		endif
        
		  = blackboardName.
		System.Byte byte0014 = blackboardName.bytes.offset0016.byte0014
		System.Byte byte00142 = blackboardName.bytes.offset0032.byte0014

		System.Int32 int32 = defaultValues.Add()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SequenceStateExtensions
	static System.Void SetBlackboardDefaultValue(ProjectM.SequenceState sequenceInstance, Unity.Entities.DynamicBuffer`1<Stunlock.Sequencer.DefaultBlackboardValueElement> defaultValues, Unity.Collections.FixedString64& blackboardName, Stunlock.Sequencer.SocketDefaultValue defaultValue, Stunlock.Sequencer.BlackboardRegisterType registerType)
		  = blackboardName.
		System.Byte byte0014 = blackboardName.bytes.offset0016.byte0014
		System.Byte byte00142 = blackboardName.bytes.offset0032.byte0014

		System.Int32 int32 = defaultValues.Add()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SequenceStateExtensions
	static System.Void SetBlackboardInput(ProjectM.SequenceState sequenceInstance, Unity.Entities.BlobArray`1<Stunlock.Sequencer.SequenceInputElement>& blackboardInputs, Unity.Entities.DynamicBuffer`1<Stunlock.Sequencer.BlackboardElement> blackBoardBuffer, Unity.Collections.FixedString64& blackboardName, T value)
		ulong local5 = 0
		ulong local6 = 0

		if ( > local5)

		    Stunlock.Sequencer.SequenceInputElement item = blackboardInputs.Item
		      = blackboardName.
		    System.Byte byte0014 = blackboardName.bytes.offset0016.byte0014
		    System.Byte byte00142 = blackboardName.bytes.offset0032.byte0014

		    System.Int32 int32 = item.CompareTo()

		    if (int32 != 0)
		        local6 += 1
		    else

		        Stunlock.Sequencer.SequenceInputElement item2 = blackboardInputs.Item
		        System.Int32 index = item2.Index

		        Unity.Entities.DynamicBuffer`1<System.Byte> dynamicBuffer = .Reinterpret<System.Byte>()

		        Unity.Collections.NativeArray`1<T> nativeArray = .AsNativeArray()

		        ..ctor()
		    endif
            
		    return


