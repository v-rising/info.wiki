Type: Epic.OnlineServices.Helper:
	Base Class: 
		System.Object

	Interfaces:

	Nested Types:
		Epic.OnlineServices.Helper/Allocation
		Epic.OnlineServices.Helper/DelegateHolder
		Epic.OnlineServices.Helper/<>c__DisplayClass69_0
		Epic.OnlineServices.Helper/<>c__99`1

	Static Field: s_Allocations
		Type: System.Collections.Generic.Dictionary`2<System.IntPtr,Epic.OnlineServices.Helper/Allocation>
		Offset in Defining Type: 0x0
		Has Default: False

	Static Field: s_Callbacks
		Type: System.Collections.Generic.Dictionary`2<System.IntPtr,Epic.OnlineServices.Helper/DelegateHolder>
		Offset in Defining Type: 0x8
		Has Default: False

	Static Field: s_StaticCallbacks
		Type: System.Collections.Generic.Dictionary`2<System.String,Epic.OnlineServices.Helper/DelegateHolder>
		Offset in Defining Type: 0x10
		Has Default: False

	Method: GetAllocationCount:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x048751A0
		Ram Offset 0x184875da0
		Virtual Method Slot: 65535

	Method: TryMarshalGet:
		Accessibility: Assembly
		Return Type: System.Boolean
		File Offset 0x026D1A80
		Ram Offset 0x1826d2680
		Virtual Method Slot: 65535

		Parameter 0:
			Name: source
			Type: T[]
			Default Value: 
		Parameter 1:
			Name: target
			Type: System.UInt32
			Default Value: 
	Method: TryMarshalGet:
		Accessibility: Assembly
		Return Type: System.Boolean
		File Offset 0x026DC6B0
		Ram Offset 0x1826dd2b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: source
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: target
			Type: T
			Default Value: 
	Method: TryMarshalGet:
		Accessibility: Assembly
		Return Type: System.Boolean
		File Offset 0x026D08C0
		Ram Offset 0x1826d14c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: source
			Type: TSource
			Default Value: 
		Parameter 1:
			Name: target
			Type: TTarget
			Default Value: 
	Method: TryMarshalGet:
		Accessibility: Assembly
		Return Type: System.Boolean
		File Offset 0x04876230
		Ram Offset 0x184876e30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: source
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: target
			Type: System.Boolean
			Default Value: 
	Method: TryMarshalGet:
		Accessibility: Assembly
		Return Type: System.Boolean
		File Offset 0x048763D0
		Ram Offset 0x184876fd0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: source
			Type: System.Boolean
			Default Value: 
		Parameter 1:
			Name: target
			Type: System.Int32
			Default Value: 
	Method: TryMarshalGet:
		Accessibility: Assembly
		Return Type: System.Boolean
		File Offset 0x04876080
		Ram Offset 0x184876c80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: source
			Type: System.Int64
			Default Value: 
		Parameter 1:
			Name: target
			Type: System.Nullable`1<System.DateTimeOffset>
			Default Value: 
	Method: TryMarshalGet:
		Accessibility: Assembly
		Return Type: System.Boolean
		File Offset 0x01E08F90
		Ram Offset 0x181e09b90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: source
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: target
			Type: T[]
			Default Value: 
		Parameter 2:
			Name: arrayLength
			Type: System.Int32
			Default Value: 
		Parameter 3:
			Name: isElementAllocated
			Type: System.Boolean
			Default Value: 
	Method: TryMarshalGet:
		Accessibility: Assembly
		Return Type: System.Boolean
		File Offset 0x01E08F00
		Ram Offset 0x181e09b00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: source
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: target
			Type: T[]
			Default Value: 
		Parameter 2:
			Name: arrayLength
			Type: System.UInt32
			Default Value: 
		Parameter 3:
			Name: isElementAllocated
			Type: System.Boolean
			Default Value: 
	Method: TryMarshalGet:
		Accessibility: Assembly
		Return Type: System.Boolean
		File Offset 0x026D28E0
		Ram Offset 0x1826d34e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: source
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: target
			Type: T[]
			Default Value: 
		Parameter 2:
			Name: arrayLength
			Type: System.Int32
			Default Value: 
	Method: TryMarshalGet:
		Accessibility: Assembly
		Return Type: System.Boolean
		File Offset 0x026D1990
		Ram Offset 0x1826d2590
		Virtual Method Slot: 65535

		Parameter 0:
			Name: source
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: target
			Type: T[]
			Default Value: 
		Parameter 2:
			Name: arrayLength
			Type: System.UInt32
			Default Value: 
	Method: TryMarshalGetHandle:
		Accessibility: Assembly
		Return Type: System.Boolean
		File Offset 0x01E08E70
		Ram Offset 0x181e09a70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: source
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: target
			Type: THandle[]
			Default Value: 
		Parameter 2:
			Name: arrayLength
			Type: System.UInt32
			Default Value: 
	Method: TryMarshalGet:
		Accessibility: Assembly
		Return Type: System.Boolean
		File Offset 0x026D2860
		Ram Offset 0x1826d3460
		Virtual Method Slot: 65535

		Parameter 0:
			Name: source
			Type: TSource[]
			Default Value: 
		Parameter 1:
			Name: target
			Type: TTarget[]
			Default Value: 
	Method: TryMarshalGet:
		Accessibility: Assembly
		Return Type: System.Boolean
		File Offset 0x026D2770
		Ram Offset 0x1826d3370
		Virtual Method Slot: 65535

		Parameter 0:
			Name: source
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: target
			Type: TTarget[]
			Default Value: 
		Parameter 2:
			Name: arrayLength
			Type: System.Int32
			Default Value: 
	Method: TryMarshalGet:
		Accessibility: Assembly
		Return Type: System.Boolean
		File Offset 0x026D5CE0
		Ram Offset 0x1826d68e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: source
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: target
			Type: TTarget[]
			Default Value: 
		Parameter 2:
			Name: arrayLength
			Type: System.UInt32
			Default Value: 
	Method: TryMarshalGet:
		Accessibility: Assembly
		Return Type: System.Boolean
		File Offset 0x026D0200
		Ram Offset 0x1826d0e00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: source
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: target
			Type: System.Nullable`1<T>
			Default Value: 
	Method: TryMarshalGet:
		Accessibility: Assembly
		Return Type: System.Boolean
		File Offset 0x04876290
		Ram Offset 0x184876e90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: source
			Type: System.Byte[]
			Default Value: 
		Parameter 1:
			Name: target
			Type: System.String
			Default Value: 
	Method: TryMarshalGet:
		Accessibility: Assembly
		Return Type: System.Boolean
		File Offset 0x04876430
		Ram Offset 0x184877030
		Virtual Method Slot: 65535

		Parameter 0:
			Name: source
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: target
			Type: System.Object
			Default Value: 
	Method: TryMarshalGet:
		Accessibility: Assembly
		Return Type: System.Boolean
		File Offset 0x048764F0
		Ram Offset 0x1848770f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: source
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: target
			Type: System.String
			Default Value: 
	Method: TryMarshalGet:
		Accessibility: Assembly
		Return Type: System.Boolean
		File Offset 0x01E09BD0
		Ram Offset 0x181e0a7d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: source
			Type: T
			Default Value: 
		Parameter 1:
			Name: target
			Type: T
			Default Value: 
		Parameter 2:
			Name: currentEnum
			Type: TEnum
			Default Value: 
		Parameter 3:
			Name: comparisonEnum
			Type: TEnum
			Default Value: 
	Method: TryMarshalGet:
		Accessibility: Assembly
		Return Type: System.Boolean
		File Offset 0x01E0CDB0
		Ram Offset 0x181e0d9b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: source
			Type: Epic.OnlineServices.ISettable
			Default Value: 
		Parameter 1:
			Name: target
			Type: TTarget
			Default Value: 
		Parameter 2:
			Name: currentEnum
			Type: TEnum
			Default Value: 
		Parameter 3:
			Name: comparisonEnum
			Type: TEnum
			Default Value: 
	Method: TryMarshalGet:
		Accessibility: Assembly
		Return Type: System.Boolean
		File Offset 0x01E09250
		Ram Offset 0x181e09e50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: source
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: target
			Type: System.Nullable`1<System.Boolean>
			Default Value: 
		Parameter 2:
			Name: currentEnum
			Type: TEnum
			Default Value: 
		Parameter 3:
			Name: comparisonEnum
			Type: TEnum
			Default Value: 
	Method: TryMarshalGet:
		Accessibility: Assembly
		Return Type: System.Boolean
		File Offset 0x01E09020
		Ram Offset 0x181e09c20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: source
			Type: T
			Default Value: 
		Parameter 1:
			Name: target
			Type: System.Nullable`1<T>
			Default Value: 
		Parameter 2:
			Name: currentEnum
			Type: TEnum
			Default Value: 
		Parameter 3:
			Name: comparisonEnum
			Type: TEnum
			Default Value: 
	Method: TryMarshalGet:
		Accessibility: Assembly
		Return Type: System.Boolean
		File Offset 0x01E0CF50
		Ram Offset 0x181e0db50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: source
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: target
			Type: T
			Default Value: 
		Parameter 2:
			Name: currentEnum
			Type: TEnum
			Default Value: 
		Parameter 3:
			Name: comparisonEnum
			Type: TEnum
			Default Value: 
	Method: TryMarshalGet:
		Accessibility: Assembly
		Return Type: System.Boolean
		File Offset 0x01E095D0
		Ram Offset 0x181e0a1d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: source
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: target
			Type: System.Nullable`1<System.IntPtr>
			Default Value: 
		Parameter 2:
			Name: currentEnum
			Type: TEnum
			Default Value: 
		Parameter 3:
			Name: comparisonEnum
			Type: TEnum
			Default Value: 
	Method: TryMarshalGet:
		Accessibility: Assembly
		Return Type: System.Boolean
		File Offset 0x01E09430
		Ram Offset 0x181e0a030
		Virtual Method Slot: 65535

		Parameter 0:
			Name: source
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: target
			Type: System.String
			Default Value: 
		Parameter 2:
			Name: currentEnum
			Type: TEnum
			Default Value: 
		Parameter 3:
			Name: comparisonEnum
			Type: TEnum
			Default Value: 
	Method: TryMarshalGet:
		Accessibility: Assembly
		Return Type: System.Boolean
		File Offset 0x026D00B0
		Ram Offset 0x1826d0cb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: source
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: target
			Type: TPublic
			Default Value: 
	Method: TryMarshalGet:
		Accessibility: Assembly
		Return Type: System.Boolean
		File Offset 0x026CFF60
		Ram Offset 0x1826d0b60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: callbackInfoAddress
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: callbackInfo
			Type: TCallbackInfo
			Default Value: 
		Parameter 2:
			Name: clientDataAddress
			Type: System.IntPtr
			Default Value: 
	Method: TryMarshalSet:
		Accessibility: Assembly
		Return Type: System.Boolean
		File Offset 0x01E22380
		Ram Offset 0x181e22f80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: target
			Type: T
			Default Value: 
		Parameter 1:
			Name: source
			Type: T
			Default Value: 
	Method: TryMarshalSet:
		Accessibility: Assembly
		Return Type: System.Boolean
		File Offset 0x01E13400
		Ram Offset 0x181e14000
		Virtual Method Slot: 65535

		Parameter 0:
			Name: target
			Type: TTarget
			Default Value: 
		Parameter 1:
			Name: source
			Type: System.Object
			Default Value: 
	Method: TryMarshalSet:
		Accessibility: Assembly
		Return Type: System.Boolean
		File Offset 0x04876AA0
		Ram Offset 0x1848776a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: target
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: source
			Type: Epic.OnlineServices.Handle
			Default Value: 
	Method: TryMarshalSet:
		Accessibility: Assembly
		Return Type: System.Boolean
		File Offset 0x01E13BB0
		Ram Offset 0x181e147b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: target
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: source
			Type: System.Nullable`1<T>
			Default Value: 
	Method: TryMarshalSet:
		Accessibility: Assembly
		Return Type: System.Boolean
		File Offset 0x01E13E80
		Ram Offset 0x181e14a80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: target
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: source
			Type: T[]
			Default Value: 
		Parameter 2:
			Name: isElementAllocated
			Type: System.Boolean
			Default Value: 
	Method: TryMarshalSet:
		Accessibility: Assembly
		Return Type: System.Boolean
		File Offset 0x01E140F0
		Ram Offset 0x181e14cf0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: target
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: source
			Type: T[]
			Default Value: 
	Method: TryMarshalSet:
		Accessibility: Assembly
		Return Type: System.Boolean
		File Offset 0x01E13D20
		Ram Offset 0x181e14920
		Virtual Method Slot: 65535

		Parameter 0:
			Name: target
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: source
			Type: T[]
			Default Value: 
		Parameter 2:
			Name: arrayLength
			Type: System.Int32
			Default Value: 
		Parameter 3:
			Name: isElementAllocated
			Type: System.Boolean
			Default Value: 
	Method: TryMarshalSet:
		Accessibility: Assembly
		Return Type: System.Boolean
		File Offset 0x01E13DD0
		Ram Offset 0x181e149d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: target
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: source
			Type: T[]
			Default Value: 
		Parameter 2:
			Name: arrayLength
			Type: System.UInt32
			Default Value: 
		Parameter 3:
			Name: isElementAllocated
			Type: System.Boolean
			Default Value: 
	Method: TryMarshalSet:
		Accessibility: Assembly
		Return Type: System.Boolean
		File Offset 0x01E13C30
		Ram Offset 0x181e14830
		Virtual Method Slot: 65535

		Parameter 0:
			Name: target
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: source
			Type: T[]
			Default Value: 
		Parameter 2:
			Name: arrayLength
			Type: System.UInt32
			Default Value: 
	Method: TryMarshalSet:
		Accessibility: Assembly
		Return Type: System.Boolean
		File Offset 0x048766F0
		Ram Offset 0x1848772f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: target
			Type: System.Int64
			Default Value: 
		Parameter 1:
			Name: source
			Type: System.Nullable`1<System.DateTimeOffset>
			Default Value: 
	Method: TryMarshalSet:
		Accessibility: Assembly
		Return Type: System.Boolean
		File Offset 0x04876690
		Ram Offset 0x184877290
		Virtual Method Slot: 65535

		Parameter 0:
			Name: target
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: source
			Type: System.Boolean
			Default Value: 
	Method: TryMarshalSet:
		Accessibility: Assembly
		Return Type: System.Boolean
		File Offset 0x04876B40
		Ram Offset 0x184877740
		Virtual Method Slot: 65535

		Parameter 0:
			Name: target
			Type: System.Byte[]
			Default Value: 
		Parameter 1:
			Name: source
			Type: System.String
			Default Value: 
		Parameter 2:
			Name: length
			Type: System.Int32
			Default Value: 
	Method: TryMarshalSet:
		Accessibility: Assembly
		Return Type: System.Boolean
		File Offset 0x04876890
		Ram Offset 0x184877490
		Virtual Method Slot: 65535

		Parameter 0:
			Name: target
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: source
			Type: System.String
			Default Value: 
	Method: TryMarshalSet:
		Accessibility: Assembly
		Return Type: System.Boolean
		File Offset 0x01E22290
		Ram Offset 0x181e22e90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: target
			Type: T
			Default Value: 
		Parameter 1:
			Name: source
			Type: T
			Default Value: 
		Parameter 2:
			Name: currentEnum
			Type: TEnum
			Default Value: 
		Parameter 3:
			Name: comparisonEnum
			Type: TEnum
			Default Value: 
		Parameter 4:
			Name: disposable
			Type: System.IDisposable
			Default Value: 
	Method: TryMarshalSet:
		Accessibility: Assembly
		Return Type: System.Boolean
		File Offset 0x01E27200
		Ram Offset 0x181e27e00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: target
			Type: TTarget
			Default Value: 
		Parameter 1:
			Name: source
			Type: Epic.OnlineServices.ISettable
			Default Value: 
		Parameter 2:
			Name: currentEnum
			Type: TEnum
			Default Value: 
		Parameter 3:
			Name: comparisonEnum
			Type: TEnum
			Default Value: 
		Parameter 4:
			Name: disposable
			Type: System.IDisposable
			Default Value: 
	Method: TryMarshalSet:
		Accessibility: Assembly
		Return Type: System.Boolean
		File Offset 0x01E196A0
		Ram Offset 0x181e1a2a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: target
			Type: T
			Default Value: 
		Parameter 1:
			Name: source
			Type: System.Nullable`1<T>
			Default Value: 
		Parameter 2:
			Name: currentEnum
			Type: TEnum
			Default Value: 
		Parameter 3:
			Name: comparisonEnum
			Type: TEnum
			Default Value: 
		Parameter 4:
			Name: disposable
			Type: System.IDisposable
			Default Value: 
	Method: TryMarshalSet:
		Accessibility: Assembly
		Return Type: System.Boolean
		File Offset 0x01E1DFD0
		Ram Offset 0x181e1ebd0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: target
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: source
			Type: Epic.OnlineServices.Handle
			Default Value: 
		Parameter 2:
			Name: currentEnum
			Type: TEnum
			Default Value: 
		Parameter 3:
			Name: comparisonEnum
			Type: TEnum
			Default Value: 
		Parameter 4:
			Name: disposable
			Type: System.IDisposable
			Default Value: 
	Method: TryMarshalSet:
		Accessibility: Assembly
		Return Type: System.Boolean
		File Offset 0x01E1E090
		Ram Offset 0x181e1ec90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: target
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: source
			Type: System.String
			Default Value: 
		Parameter 2:
			Name: currentEnum
			Type: TEnum
			Default Value: 
		Parameter 3:
			Name: comparisonEnum
			Type: TEnum
			Default Value: 
		Parameter 4:
			Name: disposable
			Type: System.IDisposable
			Default Value: 
	Method: TryMarshalSet:
		Accessibility: Assembly
		Return Type: System.Boolean
		File Offset 0x01E1DF00
		Ram Offset 0x181e1eb00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: target
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: source
			Type: System.Nullable`1<System.Boolean>
			Default Value: 
		Parameter 2:
			Name: currentEnum
			Type: TEnum
			Default Value: 
		Parameter 3:
			Name: comparisonEnum
			Type: TEnum
			Default Value: 
		Parameter 4:
			Name: disposable
			Type: System.IDisposable
			Default Value: 
	Method: TryMarshalSet:
		Accessibility: Assembly
		Return Type: System.Boolean
		File Offset 0x01E10460
		Ram Offset 0x181e11060
		Virtual Method Slot: 65535

		Parameter 0:
			Name: target
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: source
			Type: TPublic
			Default Value: 
	Method: TryMarshalSet:
		Accessibility: Assembly
		Return Type: System.Boolean
		File Offset 0x01E13F10
		Ram Offset 0x181e14b10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: target
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: source
			Type: TPublic[]
			Default Value: 
		Parameter 2:
			Name: arrayLength
			Type: System.Int32
			Default Value: 
	Method: TryMarshalSet:
		Accessibility: Assembly
		Return Type: System.Boolean
		File Offset 0x01E14050
		Ram Offset 0x181e14c50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: target
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: source
			Type: TPublic[]
			Default Value: 
		Parameter 2:
			Name: arrayLength
			Type: System.UInt32
			Default Value: 
	Method: TryMarshalSet:
		Accessibility: Assembly
		Return Type: System.Boolean
		File Offset 0x00000000
		Ram Offset 0x00000000
		Virtual Method Slot: 65535

		Parameter 0:
			Name: target
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: source
			Type: TPublic[]
			Default Value: 
		Parameter 2:
			Name: arrayLength
			Type: System.Int32
			Default Value: 
		Parameter 3:
			Name: isElementAllocated
			Type: System.Boolean
			Default Value: 
	Method: TryMarshalSet:
		Accessibility: Assembly
		Return Type: System.Boolean
		File Offset 0x00000000
		Ram Offset 0x00000000
		Virtual Method Slot: 65535

		Parameter 0:
			Name: target
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: source
			Type: TPublic[]
			Default Value: 
		Parameter 2:
			Name: arrayLength
			Type: System.UInt32
			Default Value: 
		Parameter 3:
			Name: isElementAllocated
			Type: System.Boolean
			Default Value: 
	Method: TryMarshalCopy:
		Accessibility: Assembly
		Return Type: System.Boolean
		File Offset 0x04875F80
		Ram Offset 0x184876b80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: target
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: source
			Type: System.Byte[]
			Default Value: 
	Method: TryMarshalAllocate:
		Accessibility: Assembly
		Return Type: System.Boolean
		File Offset 0x04875E10
		Ram Offset 0x184876a10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: target
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: size
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: allocation
			Type: Epic.OnlineServices.Helper/Allocation
			Default Value: 
	Method: TryMarshalAllocate:
		Accessibility: Assembly
		Return Type: System.Boolean
		File Offset 0x04875D30
		Ram Offset 0x184876930
		Virtual Method Slot: 65535

		Parameter 0:
			Name: target
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: size
			Type: System.UInt32
			Default Value: 
		Parameter 2:
			Name: allocation
			Type: Epic.OnlineServices.Helper/Allocation
			Default Value: 
	Method: TryMarshalAllocate:
		Accessibility: Assembly
		Return Type: System.Boolean
		File Offset 0x04875DA0
		Ram Offset 0x1848769a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: target
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: size
			Type: System.Int32
			Default Value: 
	Method: TryMarshalAllocate:
		Accessibility: Assembly
		Return Type: System.Boolean
		File Offset 0x04875C80
		Ram Offset 0x184876880
		Virtual Method Slot: 65535

		Parameter 0:
			Name: target
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: size
			Type: System.UInt32
			Default Value: 
	Method: TryMarshalDispose:
		Accessibility: Assembly
		Return Type: System.Boolean
		File Offset 0x026CFBA0
		Ram Offset 0x1826d07a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: disposable
			Type: TDisposable
			Default Value: 
	Method: TryMarshalDispose:
		Accessibility: Assembly
		Return Type: System.Boolean
		File Offset 0x04876020
		Ram Offset 0x184876c20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.IntPtr
			Default Value: 
	Method: TryMarshalDispose:
		Accessibility: Assembly
		Return Type: System.Boolean
		File Offset 0x026CFC20
		Ram Offset 0x1826d0820
		Virtual Method Slot: 65535

		Parameter 0:
			Name: member
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: currentEnum
			Type: TEnum
			Default Value: 
		Parameter 2:
			Name: comparisonEnum
			Type: TEnum
			Default Value: 
	Method: GetDefault:
		Accessibility: Assembly
		Return Type: T
		File Offset 0x00E9E350
		Ram Offset 0x180e9ef50
		Virtual Method Slot: 65535

	Method: AddCallback:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x04874F50
		Ram Offset 0x184875b50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: clientDataAddress
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: clientData
			Type: System.Object
			Default Value: 
		Parameter 2:
			Name: publicDelegate
			Type: System.Delegate
			Default Value: 
		Parameter 3:
			Name: privateDelegate
			Type: System.Delegate
			Default Value: 
		Parameter 4:
			Name: structDelegates
			Type: System.Delegate[]
			Default Value: 
	Method: AddStaticCallback:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x04875090
		Ram Offset 0x184875c90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: key
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: publicDelegate
			Type: System.Delegate
			Default Value: 
		Parameter 2:
			Name: privateDelegate
			Type: System.Delegate
			Default Value: 
	Method: TryAssignNotificationIdToCallback:
		Accessibility: Assembly
		Return Type: System.Boolean
		File Offset 0x048753F0
		Ram Offset 0x184875ff0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: clientDataAddress
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: notificationId
			Type: System.UInt64
			Default Value: 
	Method: TryRemoveCallbackByNotificationId:
		Accessibility: Assembly
		Return Type: System.Boolean
		File Offset 0x04877020
		Ram Offset 0x184877c20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: notificationId
			Type: System.UInt64
			Default Value: 
	Method: TryGetAndRemoveCallback:
		Accessibility: Assembly
		Return Type: System.Boolean
		File Offset 0x026C97C0
		Ram Offset 0x1826ca3c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: callbackInfoAddress
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: callback
			Type: TCallback
			Default Value: 
		Parameter 2:
			Name: callbackInfo
			Type: TCallbackInfo
			Default Value: 
	Method: TryGetStructCallback:
		Accessibility: Assembly
		Return Type: System.Boolean
		File Offset 0x026CF300
		Ram Offset 0x1826cff00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: callbackInfoAddress
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: callback
			Type: TDelegate
			Default Value: 
		Parameter 2:
			Name: callbackInfo
			Type: TCallbackInfo
			Default Value: 
	Method: TryAllocate:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x00E9E680
		Ram Offset 0x180e9f280
		Virtual Method Slot: 65535

		Parameter 0:
			Name: target
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: source
			Type: T
			Default Value: 
	Method: TryAllocate:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x0317C1C0
		Ram Offset 0x18317cdc0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: target
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: source
			Type: System.Nullable`1<T>
			Default Value: 
	Method: TryAllocate:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x04875220
		Ram Offset 0x184875e20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: target
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: source
			Type: System.String
			Default Value: 
	Method: TryAllocate:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x02F7A170
		Ram Offset 0x182f7ad70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: target
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: source
			Type: T[]
			Default Value: 
		Parameter 2:
			Name: isElementAllocated
			Type: System.Boolean
			Default Value: 
	Method: TryAllocateCacheOnly:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x02F7A010
		Ram Offset 0x182f7ac10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: target
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: source
			Type: T
			Default Value: 
	Method: TryRelease:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x04876BC0
		Ram Offset 0x1848777c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: target
			Type: System.IntPtr
			Default Value: 
	Method: TryFetch:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x02F9D090
		Ram Offset 0x182f9dc90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: source
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: target
			Type: T
			Default Value: 
	Method: TryFetch:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x02F9D450
		Ram Offset 0x182f9e050
		Virtual Method Slot: 65535

		Parameter 0:
			Name: source
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: target
			Type: System.Nullable`1<T>
			Default Value: 
	Method: TryFetchHandle:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x026BB7B0
		Ram Offset 0x1826bc3b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: source
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: target
			Type: THandle[]
			Default Value: 
		Parameter 2:
			Name: arrayLength
			Type: System.Int32
			Default Value: 
	Method: TryFetch:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x026BBD00
		Ram Offset 0x1826bc900
		Virtual Method Slot: 65535

		Parameter 0:
			Name: source
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: target
			Type: T[]
			Default Value: 
		Parameter 2:
			Name: arrayLength
			Type: System.Int32
			Default Value: 
		Parameter 3:
			Name: isElementAllocated
			Type: System.Boolean
			Default Value: 
	Method: TryFetch:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x04875B20
		Ram Offset 0x184876720
		Virtual Method Slot: 65535

		Parameter 0:
			Name: source
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: target
			Type: System.String
			Default Value: 
	Method: TryConvert:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x02F9CC00
		Ram Offset 0x182f9d800
		Virtual Method Slot: 65535

		Parameter 0:
			Name: source
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: target
			Type: THandle
			Default Value: 
	Method: TryConvert:
		Accessibility: Assembly
		Return Type: System.Boolean
		File Offset 0x02F9B380
		Ram Offset 0x182f9bf80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: source
			Type: TSource
			Default Value: 
		Parameter 1:
			Name: target
			Type: TTarget
			Default Value: 
	Method: TryConvert:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x04875830
		Ram Offset 0x184876430
		Virtual Method Slot: 65535

		Parameter 0:
			Name: source
			Type: Epic.OnlineServices.Handle
			Default Value: 
		Parameter 1:
			Name: target
			Type: System.IntPtr
			Default Value: 
	Method: TryConvert:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x04875A00
		Ram Offset 0x184876600
		Virtual Method Slot: 65535

		Parameter 0:
			Name: source
			Type: System.Byte[]
			Default Value: 
		Parameter 1:
			Name: target
			Type: System.String
			Default Value: 
	Method: TryConvert:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x048756B0
		Ram Offset 0x1848762b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: source
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: target
			Type: System.Byte[]
			Default Value: 
		Parameter 2:
			Name: length
			Type: System.Int32
			Default Value: 
	Method: TryConvert:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x048757A0
		Ram Offset 0x1848763a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: source
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: target
			Type: System.Byte[]
			Default Value: 
	Method: TryConvert:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x02F9B480
		Ram Offset 0x182f9c080
		Virtual Method Slot: 65535

		Parameter 0:
			Name: source
			Type: T[]
			Default Value: 
		Parameter 1:
			Name: target
			Type: System.Int32
			Default Value: 
	Method: TryConvert:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x02F9B4A0
		Ram Offset 0x182f9c0a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: source
			Type: T[]
			Default Value: 
		Parameter 1:
			Name: target
			Type: System.UInt32
			Default Value: 
	Method: TryConvert:
		Accessibility: Assembly
		Return Type: System.Boolean
		File Offset 0x02F9B540
		Ram Offset 0x182f9c140
		Virtual Method Slot: 65535

		Parameter 0:
			Name: source
			Type: TSource[]
			Default Value: 
		Parameter 1:
			Name: target
			Type: TTarget[]
			Default Value: 
	Method: TryConvert:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x04875820
		Ram Offset 0x184876420
		Virtual Method Slot: 65535

		Parameter 0:
			Name: source
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: target
			Type: System.Boolean
			Default Value: 
	Method: TryConvert:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x04875550
		Ram Offset 0x184876150
		Virtual Method Slot: 65535

		Parameter 0:
			Name: source
			Type: System.Boolean
			Default Value: 
		Parameter 1:
			Name: target
			Type: System.Int32
			Default Value: 
	Method: TryConvert:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x04875560
		Ram Offset 0x184876160
		Virtual Method Slot: 65535

		Parameter 0:
			Name: source
			Type: System.Nullable`1<System.DateTimeOffset>
			Default Value: 
		Parameter 1:
			Name: target
			Type: System.Int64
			Default Value: 
	Method: TryConvert:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x04875890
		Ram Offset 0x184876490
		Virtual Method Slot: 65535

		Parameter 0:
			Name: source
			Type: System.Int64
			Default Value: 
		Parameter 1:
			Name: target
			Type: System.Nullable`1<System.DateTimeOffset>
			Default Value: 
	Method: CanRemoveCallback:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x00E9E0E0
		Ram Offset 0x180e9ece0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: clientDataAddress
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: callbackInfo
			Type: TCallbackInfo
			Default Value: 
	Method: TryGetAndRemoveCallback:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x026CD4B0
		Ram Offset 0x1826ce0b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: clientDataAddress
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: callbackInfo
			Type: TCallbackInfo
			Default Value: 
		Parameter 2:
			Name: callback
			Type: TCallback
			Default Value: 
	Method: TryGetStaticCallback:
		Accessibility: Assembly
		Return Type: System.Boolean
		File Offset 0x026CF0F0
		Ram Offset 0x1826cfcf0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: key
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: callback
			Type: TCallback
			Default Value: 
	Method: TryGetStructCallback:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x026CF7B0
		Ram Offset 0x1826d03b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: clientDataAddress
			Type: System.IntPtr
			Default Value: 
		Parameter 1:
			Name: structCallback
			Type: TCallback
			Default Value: 
	Method: .cctor:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04877200
		Ram Offset 0x184877e00
		Virtual Method Slot: 65535
