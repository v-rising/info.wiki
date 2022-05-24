Type: ProjectM.Audio.IdleAISoundComponent:
	Base Class: 
		UnityEngine.MonoBehaviour

	Interfaces:
		Unity.Entities.IConvertGameObjectToEntity

	Nested Types:
		ProjectM.Audio.IdleAISoundComponent/IdleSound

	Static Field: audioPitchSemitonesToRatioScale
		Type: System.Single
		Offset in Defining Type: 0x0
		Has Default: False

	Static Field: audioPitchRatioToSemitonesScale
		Type: System.Single
		Offset in Defining Type: 0x4
		Has Default: False

	Field: IdleSounds
		Type: System.Collections.Generic.List`1<ProjectM.Audio.IdleAISoundComponent/IdleSound>
		Offset in Defining Type: 0x18
		Has Default: False

	Method: AudioVolumeConvertRatioToDecibel:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x033CA660
		Ram Offset 0x1833cb860
		Virtual Method Slot: 65535

		Parameter 0:
			Name: volumeRatio
			Type: System.Single
			Default Value: 
	Method: AudioVolumeConvertDecibelToRatio:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x033CA640
		Ram Offset 0x1833cb840
		Virtual Method Slot: 65535

		Parameter 0:
			Name: volumeDecibel
			Type: System.Single
			Default Value: 
	Method: AudioPitchSemitonesToRatio:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x033CA5D0
		Ram Offset 0x1833cb7d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: pitchSemitones
			Type: System.Single
			Default Value: 
	Method: AudioPitchRatioToSemitones:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x033CA540
		Ram Offset 0x1833cb740
		Virtual Method Slot: 65535

		Parameter 0:
			Name: pitchRatio
			Type: System.Single
			Default Value: 
	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x033CA690
		Ram Offset 0x1833cb890
		Virtual Method Slot: 4

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: dstManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 2:
			Name: conversionSystem
			Type: GameObjectConversionSystem
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x033CA9E0
		Ram Offset 0x1833cbbe0
		Virtual Method Slot: 65535

	Method: .cctor:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x033CA960
		Ram Offset 0x1833cbb60
		Virtual Method Slot: 65535
