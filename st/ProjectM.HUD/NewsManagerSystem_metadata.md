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
		File Offset 0x0082E530
		Ram Offset 0x18082f130
		Virtual Method Slot: 65535

	Method: get_HasData:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x0082E540
		Ram Offset 0x18082f140
		Virtual Method Slot: 65535

	Method: get_AdsCount:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x0082E400
		Ram Offset 0x18082f000
		Virtual Method Slot: 65535

	Method: get_NewsCount:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x0082E550
		Ram Offset 0x18082f150
		Virtual Method Slot: 65535

	Method: get_CurrentAdsIndex:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x007C9640
		Ram Offset 0x1807ca240
		Virtual Method Slot: 65535

	Method: get_CurrentNewsIndex:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x007C9630
		Ram Offset 0x1807ca230
		Virtual Method Slot: 65535

	Method: get_AdsProgress:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x0082E480
		Ram Offset 0x18082f080
		Virtual Method Slot: 65535

	Method: get_NewsProgress:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x0082E5E0
		Ram Offset 0x18082f1e0
		Virtual Method Slot: 65535

	Method: get_NewsData:
		Accessibility: Public
		Return Type: ProjectM.UI.NewsData
		File Offset 0x007C9620
		Ram Offset 0x1807ca220
		Virtual Method Slot: 65535

	Method: get_NewsDataTimestamp:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x0082E5D0
		Ram Offset 0x18082f1d0
		Virtual Method Slot: 65535

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0082DCB0
		Ram Offset 0x18082e8b0
		Virtual Method Slot: 5

	Method: SetAdsProgression:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0082DD50
		Ram Offset 0x18082e950
		Virtual Method Slot: 65535

		Parameter 0:
			Name: progress
			Type: System.Boolean
			Default Value: 
	Method: SetNewsProgression:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0082DD60
		Ram Offset 0x18082e960
		Virtual Method Slot: 65535

		Parameter 0:
			Name: progress
			Type: System.Boolean
			Default Value: 
	Method: SetNextDownload:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0082DD70
		Ram Offset 0x18082e970
		Virtual Method Slot: 65535

		Parameter 0:
			Name: t
			Type: System.Single
			Default Value: 
	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0082DCF0
		Ram Offset 0x18082e8f0
		Virtual Method Slot: 13

	Method: UpdateDisplayProgress:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0082DE40
		Ram Offset 0x18082ea40
		Virtual Method Slot: 65535

	Method: SwitchAds:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0082DDA0
		Ram Offset 0x18082e9a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: change
			Type: System.Int32
			Default Value: 
	Method: SwitchNews:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0082DDF0
		Ram Offset 0x18082e9f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: change
			Type: System.Int32
			Default Value: 
	Method: mod:
		Accessibility: Private
		Return Type: System.Int32
		File Offset 0x0082E690
		Ram Offset 0x18082f290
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
		File Offset 0x0082DFF0
		Ram Offset 0x18082ebf0
		Virtual Method Slot: 65535

	Method: ResetDataTimestamp:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0082DD20
		Ram Offset 0x18082e920
		Virtual Method Slot: 65535

	Method: ResetIndexes:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0082DD40
		Ram Offset 0x18082e940
		Virtual Method Slot: 65535

	Method: getTimeNow:
		Accessibility: Private
		Return Type: System.Single
		File Offset 0x0082E3F0
		Ram Offset 0x18082eff0
		Virtual Method Slot: 65535

	Method: ClearWebRequest:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0082DC60
		Ram Offset 0x18082e860
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0082E3C0
		Ram Offset 0x18082efc0
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x0043ACE0
		Ram Offset 0x18043b8e0
		Virtual Method Slot: 4
