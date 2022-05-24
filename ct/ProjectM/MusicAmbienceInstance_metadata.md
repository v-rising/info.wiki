Type: ProjectM.Audio.MusicAmbienceInstance:
	Base Class: 
		System.ValueType

	Interfaces:

	Field: _StudioManagerSystem
		Type: ProjectM.Audio.StudioManagerSystem
		Offset in Defining Type: 0x0
		Has Default: False

	Field: _EventGuid
		Type: System.Guid
		Offset in Defining Type: 0x8
		Has Default: False

	Field: _TrackParameterName
		Type: System.String
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _EventInstance
		Type: FMOD.Studio.EventInstance
		Offset in Defining Type: 0x20
		Has Default: False

	Field: _NewData
		Type: ProjectM.Audio.MusicAmbienceData
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _CurrentData
		Type: ProjectM.Audio.MusicAmbienceData
		Offset in Defining Type: 0x38
		Has Default: False

	Field: Play
		Type: System.Boolean
		Offset in Defining Type: 0x48
		Has Default: False

	Field: OverrideData
		Type: System.Nullable`1<ProjectM.Audio.MusicAmbienceData>
		Offset in Defining Type: 0x4C
		Has Default: False

	Method: Initialize:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x035D6F10
		Ram Offset 0x1835d8110
		Virtual Method Slot: 65535

		Parameter 0:
			Name: studioManagerSystem
			Type: ProjectM.Audio.StudioManagerSystem
			Default Value: 
		Parameter 1:
			Name: eventGuid
			Type: System.Guid
			Default Value: 
		Parameter 2:
			Name: trackParameterName
			Type: System.String
			Default Value: 
	Method: SetData:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0195F2D0
		Ram Offset 0x1819604d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: ProjectM.Audio.MusicAmbienceData
			Default Value: 
	Method: Stop:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x035D71B0
		Ram Offset 0x1835d83b0
		Virtual Method Slot: 65535

	Method: GetNewData:
		Accessibility: Private
		Return Type: ProjectM.Audio.MusicAmbienceData
		File Offset 0x035D6E90
		Ram Offset 0x1835d8090
		Virtual Method Slot: 65535

	Method: Update:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x035D71F0
		Ram Offset 0x1835d83f0
		Virtual Method Slot: 65535

	Method: SetParameters:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x035D6F80
		Ram Offset 0x1835d8180
		Virtual Method Slot: 65535
