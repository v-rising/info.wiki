Type: ProjectM.Sequencer.BoneFromEntityHelper:
	Base Class: 
		System.Object

	Interfaces:

	Method: Function:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01DF7380
		Ram Offset 0x181df8580
		Virtual Method Slot: 65535

		Parameter 0:
			Name: blackboard
			Type: Stunlock.Sequencer.Blackboard
			Default Value: 
		Parameter 1:
			Name: boneRequests
			Type: Unity.Collections.NativeList`1<ProjectM.Hybrid.BoneRequest>
			Default Value: 
		Parameter 2:
			Name: boneResults
			Type: Unity.Collections.NativeList`1<Unity.Transforms.LocalToWorld>
			Default Value: 
		Parameter 3:
			Name: getLocalToWorld
			Type: Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.LocalToWorld>
			Default Value: 
		Parameter 4:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 5:
			Name: bone
			Type: Stunlock.Sequencer.HybridBoneEnum
			Default Value: 
		Parameter 6:
			Name: requestParameterIndex
			Type: System.Int32
			Default Value: 
		Parameter 7:
			Name: outputPositionIndex
			Type: System.Nullable`1<System.Int32>
			Default Value: 
		Parameter 8:
			Name: outputRotationIndex
			Type: System.Nullable`1<System.Int32>
			Default Value: 
		Parameter 9:
			Name: playbackType
			Type: Stunlock.Sequencer.GraphPlaybackType
			Default Value: 