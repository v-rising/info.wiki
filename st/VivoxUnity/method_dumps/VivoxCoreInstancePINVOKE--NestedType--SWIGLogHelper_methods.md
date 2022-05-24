Type: SWIGLogHelper


	Generated Pseudocode:

	Declaring Type: VivoxCoreInstancePINVOKE/SWIGLogHelper
	static System.Void SWIGRegisterLogCallback_VivoxCoreInstance(VivoxCoreInstancePINVOKE/SWIGLogHelper/SWIGLogDelegate stringDelegate)

		[instruction error - managed method being called is null]
		return



	Generated Pseudocode:

	Declaring Type: VivoxCoreInstancePINVOKE/SWIGLogHelper
	static System.Void Vx_Log_Event(vx_log_level severity, System.String source, System.String message)
		System.Int32 local3 = severity.value__
		ulong local4 = 0

		System.Int32 int32 = VivoxCoreInstancePINVOKE.vx_is_initialized()

		if (int32 == 1)
		    ulong local6 = 0

		    VivoxUnity.VivoxDebug instance = VivoxUnity.VivoxDebug.Instance

		    System.String string = System.String.Concat(source, message) //(String str0, String str1)

		    instance.DebugMessage()
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: VivoxCoreInstancePINVOKE/SWIGLogHelper
	static System.Void .cctor()
		VivoxCoreInstancePINVOKE/SWIGLogHelper/SWIGLogDelegate sWIGLogDelegate = new VivoxCoreInstancePINVOKE/SWIGLogHelper/SWIGLogDelegate()
		sWIGLogDelegate.method_ptr = Vx_Log_Event
		sWIGLogDelegate.method = Vx_Log_Event
		. = sWIGLogDelegate
		  = .

		[instruction error - managed method being called is null]
		return



	Generated Pseudocode:

	Declaring Type: VivoxCoreInstancePINVOKE/SWIGLogHelper
	System.Void .ctor()

		base..ctor()
		return


