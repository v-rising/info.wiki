Type: ProjectM.UI.LocalizedTimeBuilder:
	Base Class: 
		System.ValueType

	Interfaces:

	Field: _TimeString
		Type: StunLocalization.LocalizedString
		Offset in Defining Type: 0x0
		Has Default: False

	Field: _TimeValueStrings
		Type: System.Collections.Generic.List`1<StunLocalization.LocalizedString>
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _DaysText
		Type: StunLocalization.LocalizedString
		Offset in Defining Type: 0x30
		Has Default: False

	Field: _HoursText
		Type: StunLocalization.LocalizedString
		Offset in Defining Type: 0x58
		Has Default: False

	Field: _MinutesText
		Type: StunLocalization.LocalizedString
		Offset in Defining Type: 0x80
		Has Default: False

	Field: _SecondsText
		Type: StunLocalization.LocalizedString
		Offset in Defining Type: 0xA8
		Has Default: False

	Method: _ValidateTimeValueLength:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04C1E4B0
		Ram Offset 0x184c1f0b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: length
			Type: System.Int32
			Default Value: 
	Method: BuildTimeString:
		Accessibility: Public
		Return Type: StunLocalization.LocalizedString
		File Offset 0x04C1CD30
		Ram Offset 0x184c1d930
		Virtual Method Slot: 65535

		Parameter 0:
			Name: timeLeft
			Type: System.Single
			Default Value: 
		Parameter 1:
			Name: keys
			Type: ProjectM.UI.TimeLocalizationKeys
			Default Value: 
		Parameter 2:
			Name: seperator
			Type: ProjectM.UI.TimeValueSeperator
			Default Value: 
	Method: GetTimeString:
		Accessibility: Private
		Return Type: System.String
		File Offset 0x04C1E470
		Ram Offset 0x184c1f070
		Virtual Method Slot: 65535

		Parameter 0:
			Name: keys
			Type: ProjectM.UI.TimeLocalizationKeys
			Default Value: 
		Parameter 1:
			Name: type
			Type: ProjectM.UI.TimeType
			Default Value: 
		Parameter 2:
			Name: value
			Type: System.Int32
			Default Value: 
	Method: GetLocalizedTimeString:
		Accessibility: Public
		Return Type: StunLocalization.LocalizedString
		File Offset 0x04C1E0B0
		Ram Offset 0x184c1ecb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: keys
			Type: ProjectM.UI.TimeLocalizationKeys
			Default Value: 
		Parameter 1:
			Name: type
			Type: ProjectM.UI.TimeType
			Default Value: 
		Parameter 2:
			Name: value
			Type: System.Int32
			Default Value: 