Type: Epic.OnlineServices.Metrics.BeginPlayerSessionOptionsAccountId:
	Base Class: 
		System.Object

	Interfaces:
		Epic.OnlineServices.ISettable

	Field: m_AccountIdType
		Type: Epic.OnlineServices.Metrics.MetricsAccountIdType
		Offset in Defining Type: 0x10
		Has Default: False

	Field: m_Epic
		Type: Epic.OnlineServices.EpicAccountId
		Offset in Defining Type: 0x18
		Has Default: False

	Field: m_External
		Type: System.String
		Offset in Defining Type: 0x20
		Has Default: False

	Method: get_AccountIdType:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Metrics.MetricsAccountIdType
		File Offset 0x004C2320
		Ram Offset 0x1804c2f20
		Virtual Method Slot: 65535

	Method: set_AccountIdType:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00D927F0
		Ram Offset 0x180d933f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.Metrics.MetricsAccountIdType
			Default Value: 
	Method: get_Epic:
		Accessibility: Public
		Return Type: Epic.OnlineServices.EpicAccountId
		File Offset 0x0479E350
		Ram Offset 0x18479ef50
		Virtual Method Slot: 65535

	Method: set_Epic:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0479E570
		Ram Offset 0x18479f170
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.EpicAccountId
			Default Value: 
	Method: get_External:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x0479E3F0
		Ram Offset 0x18479eff0
		Virtual Method Slot: 65535

	Method: set_External:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0479E610
		Ram Offset 0x18479f210
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: op_Implicit:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Metrics.BeginPlayerSessionOptionsAccountId
		File Offset 0x0479E490
		Ram Offset 0x18479f090
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.EpicAccountId
			Default Value: 
	Method: op_Implicit:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Metrics.BeginPlayerSessionOptionsAccountId
		File Offset 0x0479E500
		Ram Offset 0x18479f100
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: Set:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x0479DF90
		Ram Offset 0x18479eb90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: System.Nullable`1<Epic.OnlineServices.Metrics.BeginPlayerSessionOptionsAccountIdInternal>
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0479E130
		Ram Offset 0x18479ed30
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x000C8910
		Ram Offset 0x1800c9510
		Virtual Method Slot: 65535
