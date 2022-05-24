Type: ProjectM.UI.NewsManagerSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Field: DOWNLOAD_INTERVAL_NORMAL
		Type: System.Single
		Offset in Defining Type: 0x18
		Has Default: False

	Field: DOWNLOAD_INTERVAL_ERROR
		Type: System.Single
		Offset in Defining Type: 0x1C
		Has Default: False

	Field: RETRY_INTERVAL
		Type: System.Single
		Offset in Defining Type: 0x20
		Has Default: False

	Field: _SourceURL
		Type: System.String
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _AdsProgressionEnabled
		Type: System.Boolean
		Offset in Defining Type: 0x30
		Has Default: False

	Field: _NewsProgressionEnabled
		Type: System.Boolean
		Offset in Defining Type: 0x31
		Has Default: False

	Field: _NextDownloadTime
		Type: System.Single
		Offset in Defining Type: 0x34
		Has Default: False

	Field: _NewsDataTimestamp
		Type: System.Single
		Offset in Defining Type: 0x38
		Has Default: False

	Field: _WebRequest
		Type: UnityEngine.Networking.UnityWebRequest
		Offset in Defining Type: 0x40
		Has Default: False

	Field: _NewsData
		Type: ProjectM.UI.NewsData
		Offset in Defining Type: 0x48
		Has Default: False

	Field: _ErrorCounter
		Type: System.Int32
		Offset in Defining Type: 0x50
		Has Default: False

	Field: _CurrentAdsIndex
		Type: System.Int32
		Offset in Defining Type: 0x54
		Has Default: False

	Field: _CurrentNewsIndex
		Type: System.Int32
		Offset in Defining Type: 0x58
		Has Default: False

	Field: _CurrentAdsProgress
		Type: System.Single
		Offset in Defining Type: 0x5C
		Has Default: False

	Field: _CurrentNewsProgress
		Type: System.Single
		Offset in Defining Type: 0x60
		Has Default: False

	Field: _CurrentView
		Type: ProjectM.UI.ViewLocation
		Offset in Defining Type: 0x64
		Has Default: False

	Method: get_DownloadInProgress:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x01C5EB70
		Ram Offset 0x181c5fd70
		Virtual Method Slot: 65535

	Method: get_HasData:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x01E0A9A0
		Ram Offset 0x181e0bba0
		Virtual Method Slot: 65535

	Method: get_AdsCount:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x01E0A870
		Ram Offset 0x181e0ba70
		Virtual Method Slot: 65535

	Method: get_NewsCount:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x01E0A9B0
		Ram Offset 0x181e0bbb0
		Virtual Method Slot: 65535

	Method: get_CurrentAdsIndex:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x00C76BA0
		Ram Offset 0x180c77da0
		Virtual Method Slot: 65535

	Method: get_CurrentNewsIndex:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x00C81F80
		Ram Offset 0x180c83180
		Virtual Method Slot: 65535

	Method: get_AdsProgress:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x01E0A8F0
		Ram Offset 0x181e0baf0
		Virtual Method Slot: 65535

	Method: get_NewsProgress:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x01E0AA40
		Ram Offset 0x181e0bc40
		Virtual Method Slot: 65535

	Method: get_NewsData:
		Accessibility: Public
		Return Type: ProjectM.UI.NewsData
		File Offset 0x00C71F10
		Ram Offset 0x180c73110
		Virtual Method Slot: 65535

	Method: get_NewsDataTimestamp:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x01E0AA30
		Ram Offset 0x181e0bc30
		Virtual Method Slot: 65535

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01E0A130
		Ram Offset 0x181e0b330
		Virtual Method Slot: 5

	Method: SetAdsProgression:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00DCC610
		Ram Offset 0x180dcd810
		Virtual Method Slot: 65535

		Parameter 0:
			Name: progress
			Type: System.Boolean
			Default Value: 
	Method: SetNewsProgression:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01E0A1D0
		Ram Offset 0x181e0b3d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: progress
			Type: System.Boolean
			Default Value: 
	Method: SetNextDownload:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01E0A1E0
		Ram Offset 0x181e0b3e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: t
			Type: System.Single
			Default Value: 
	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01E0A170
		Ram Offset 0x181e0b370
		Virtual Method Slot: 13

	Method: UpdateDisplayProgress:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01E0A2B0
		Ram Offset 0x181e0b4b0
		Virtual Method Slot: 65535

	Method: SwitchAds:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01E0A210
		Ram Offset 0x181e0b410
		Virtual Method Slot: 65535

		Parameter 0:
			Name: change
			Type: System.Int32
			Default Value: 
	Method: SwitchNews:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01E0A260
		Ram Offset 0x181e0b460
		Virtual Method Slot: 65535

		Parameter 0:
			Name: change
			Type: System.Int32
			Default Value: 
	Method: mod:
		Accessibility: Private
		Return Type: System.Int32
		File Offset 0x01E0AAF0
		Ram Offset 0x181e0bcf0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: x
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: m
			Type: System.Int32
			Default Value: 
	Method: UpdateDownloader:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01E0A460
		Ram Offset 0x181e0b660
		Virtual Method Slot: 65535

	Method: ResetDataTimestamp:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01E0A1A0
		Ram Offset 0x181e0b3a0
		Virtual Method Slot: 65535

	Method: ResetIndexes:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01E0A1C0
		Ram Offset 0x181e0b3c0
		Virtual Method Slot: 65535

	Method: getTimeNow:
		Accessibility: Private
		Return Type: System.Single
		File Offset 0x01E0A860
		Ram Offset 0x181e0ba60
		Virtual Method Slot: 65535

	Method: ClearWebRequest:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01E0A0E0
		Ram Offset 0x181e0b2e0
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01E0A830
		Ram Offset 0x181e0ba30
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x00C75EE0
		Ram Offset 0x180c770e0
		Virtual Method Slot: 4
