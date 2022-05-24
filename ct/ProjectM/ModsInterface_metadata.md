Type: Epic.OnlineServices.Mods.ModsInterface:
	Base Class: 
		Epic.OnlineServices.Handle

	Interfaces:

	Static Field: CopymodinfoApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: EnumeratemodsApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: InstallmodApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: ModIdentifierApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: ModinfoApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: UninstallmodApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: UpdatemodApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C75EE0
		Ram Offset 0x180c770e0
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01DBD3B0
		Ram Offset 0x181dbe5b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: innerHandle
			Type: System.IntPtr
			Default Value: 
	Method: CopyModInfo:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x035C7670
		Ram Offset 0x1835c8870
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.Mods.CopyModInfoOptions
			Default Value: 
		Parameter 1:
			Name: outEnumeratedMods
			Type: Epic.OnlineServices.Mods.ModInfo
			Default Value: 
	Method: EnumerateMods:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x035C7770
		Ram Offset 0x1835c8970
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.Mods.EnumerateModsOptions
			Default Value: 
		Parameter 1:
			Name: clientData
			Type: System.Object
			Default Value: 
		Parameter 2:
			Name: completionDelegate
			Type: Epic.OnlineServices.Mods.OnEnumerateModsCallback
			Default Value: 
	Method: InstallMod:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x035C78B0
		Ram Offset 0x1835c8ab0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.Mods.InstallModOptions
			Default Value: 
		Parameter 1:
			Name: clientData
			Type: System.Object
			Default Value: 
		Parameter 2:
			Name: completionDelegate
			Type: Epic.OnlineServices.Mods.OnInstallModCallback
			Default Value: 
	Method: UninstallMod:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x035C7C70
		Ram Offset 0x1835c8e70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.Mods.UninstallModOptions
			Default Value: 
		Parameter 1:
			Name: clientData
			Type: System.Object
			Default Value: 
		Parameter 2:
			Name: completionDelegate
			Type: Epic.OnlineServices.Mods.OnUninstallModCallback
			Default Value: 
	Method: UpdateMod:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x035C7DB0
		Ram Offset 0x1835c8fb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.Mods.UpdateModOptions
			Default Value: 
		Parameter 1:
			Name: clientData
			Type: System.Object
			Default Value: 
		Parameter 2:
			Name: completionDelegate
			Type: Epic.OnlineServices.Mods.OnUpdateModCallback
			Default Value: 
	Method: OnEnumerateModsCallbackInternalImplementation:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x035C79F0
		Ram Offset 0x1835c8bf0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.IntPtr
			Default Value: 
	Method: OnInstallModCallbackInternalImplementation:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x035C7A90
		Ram Offset 0x1835c8c90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.IntPtr
			Default Value: 
	Method: OnUninstallModCallbackInternalImplementation:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x035C7B30
		Ram Offset 0x1835c8d30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.IntPtr
			Default Value: 
	Method: OnUpdateModCallbackInternalImplementation:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x035C7BD0
		Ram Offset 0x1835c8dd0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.IntPtr
			Default Value: 