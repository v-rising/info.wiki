Type: VoiceData


	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.VoiceData
	System.Void .ctor(Unity.Collections.Allocator allocator)
		System.Int32 local2 = allocator.value__
		ulong local3 = 0

		..ctor()
		ulong local4 = 0
		this.Voices = local3

		..ctor()
		this.VoiceInstances = local4
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.VoiceData
	System.Void Clear()

		this.Clear()

		.Clear()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.VoiceData
	System.Void CopyFrom(ProjectM.Sequencer.VoiceData other)

		this.Clear()

		.Clear()
		Unity.Collections.NativeList`1<ProjectM.Sequencer.VoiceInstance> voiceInstances = other.VoiceInstances

		Unity.Collections.NativeArray`1<T> nativeArray = Unity.Collections.NativeList`1.op_Implicit()

		this.AddRange()
		Unity.Collections.NativeList`1<ProjectM.Sequencer.VoiceInstance> voiceInstances2 = other.VoiceInstances

		Unity.Collections.NativeArray`1<T> nativeArray2 = Unity.Collections.NativeList`1.op_Implicit()

		.AddRange()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.VoiceData
	System.Void Dispose()

		this.Dispose()

		.Dispose()
		return


