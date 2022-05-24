Type: Epic.OnlineServices.RTCAudio.AudioInputDeviceInfoInternal:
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
		File Offset 0x0493F5D0
		Ram Offset 0x1849401d0
		Virtual Method Slot: 65535

	Method: set_DefaultDevice:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0493F720
		Ram Offset 0x184940320
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: get_DeviceId:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x0493F640
		Ram Offset 0x184940240
		Virtual Method Slot: 65535

	Method: set_DeviceId:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0493F790
		Ram Offset 0x184940390
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_DeviceName:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x0493F6B0
		Ram Offset 0x1849402b0
		Virtual Method Slot: 65535

	Method: set_DeviceName:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0493F800
		Ram Offset 0x184940400
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0493F410
		Ram Offset 0x184940010
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: Epic.OnlineServices.RTCAudio.AudioInputDeviceInfo
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0493F540
		Ram Offset 0x184940140
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0493F3A0
		Ram Offset 0x18493ffa0
		Virtual Method Slot: 5
