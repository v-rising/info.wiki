Type: StunLocalization.LocalizationSettings:
	Base Class: 
		System.ValueType

	Interfaces:

	Field: OnError
		Type: System.Action`1<System.String>
		Offset in Defining Type: 0x0
		Has Default: False

	Field: OnWarning
		Type: System.Action`1<System.String>
		Offset in Defining Type: 0x8
		Has Default: False

	Field: OnLog
		Type: System.Action`1<System.String>
		Offset in Defining Type: 0x10
		Has Default: False

	Field: GetCodes
		Type: System.Func`1<System.Collections.Generic.List`1<StunLocalization.LocalizationCode>>
		Offset in Defining Type: 0x18
		Has Default: False

	Field: DefaultLanguage
		Type: System.String
		Offset in Defining Type: 0x20
		Has Default: False

	Field: LocalizationPath
		Type: System.String
		Offset in Defining Type: 0x28
		Has Default: False
