Type: ProjectM.ServerVoipSettings:
	Base Class: 
		ProjectM.Shared.SettingsBase

	Interfaces:

	Static Field: DefaultPath
		Type: System.String
		Offset in Defining Type: 0x0
		Has Default: False

	Static Field: LocalPath
		Type: System.String
		Offset in Defining Type: 0x8
		Has Default: False

	Field: VOIPEnabled
		Type: System.Boolean
		Offset in Defining Type: 0x20
		Has Default: False

	Field: VOIPIssuer
		Type: System.String
		Offset in Defining Type: 0x28
		Has Default: False

	Field: VOIPSecret
		Type: System.String
		Offset in Defining Type: 0x30
		Has Default: False

	Field: VOIPAppUserId
		Type: System.String
		Offset in Defining Type: 0x38
		Has Default: False

	Field: VOIPAppUserPwd
		Type: System.String
		Offset in Defining Type: 0x40
		Has Default: False

	Field: VOIPVivoxDomain
		Type: System.String
		Offset in Defining Type: 0x48
		Has Default: False

	Field: VOIPAPIEndpoint
		Type: System.String
		Offset in Defining Type: 0x50
		Has Default: False

	Field: VOIPConversationalDistance
		Type: System.Int32
		Offset in Defining Type: 0x58
		Has Default: False

	Field: VOIPAudibleDistance
		Type: System.Int32
		Offset in Defining Type: 0x5C
		Has Default: False

	Field: VOIPFadeIntensity
		Type: System.Single
		Offset in Defining Type: 0x60
		Has Default: False

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00BCB3E0
		Ram Offset 0x180bcbfe0
		Virtual Method Slot: 65535

	Method: .cctor:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00BCB2D0
		Ram Offset 0x180bcbed0
		Virtual Method Slot: 65535
