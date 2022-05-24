Type: Epic.OnlineServices.RTCAudio.AudioOutputDeviceInfoInternal:
	Base Class: 
		System.ValueType

	Interfaces:
		Epic.OnlineServices.ISettable
		System.IDisposable

	Field: m_ApiVersion
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: False

	Field: m_DefaultDevice
		Type: System.Int32
		Offset in Defining Type: 0x4
		Has Default: False

	Field: m_DeviceId
		Type: System.IntPtr
		Offset in Defining Type: 0x8
		Has Default: False

	Field: m_DeviceName
		Type: System.IntPtr
		Offset in Defining Type: 0x10
		Has Default: False

	Method: get_DefaultDevice:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x022D9860
		Ram Offset 0x1822daa60
		Virtual Method Slot: 65535

	Method: set_DefaultDevice:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x022D99B0
		Ram Offset 0x1822dabb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: get_DeviceId:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x022D98D0
		Ram Offset 0x1822daad0
		Virtual Method Slot: 65535

	Method: set_DeviceId:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x022D9A20
		Ram Offset 0x1822dac20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_DeviceName:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x022D9940
		Ram Offset 0x1822dab40
		Virtual Method Slot: 65535

	Method: set_DeviceName:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x022D9A90
		Ram Offset 0x1822dac90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x022D96A0
		Ram Offset 0x1822da8a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: Epic.OnlineServices.RTCAudio.AudioOutputDeviceInfo
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x022D97D0
		Ram Offset 0x1822da9d0
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x022D9630
		Ram Offset 0x1822da830
		Virtual Method Slot: 5
