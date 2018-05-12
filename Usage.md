## Extracting the timeslots from all the non-GPRS `Immediate Assignment`s

	cfile=
	arfcn=

	echo $cfile $arfcn
	json0C $cfile $arfcn
	parse.py 0C $cfile.0C.json
	slot=

## Finding empty frames around the `Ciphering Mode Command`

	echo $cfile $arfcn $slot
	jsonXS $cfile $arfcn $slot
	parse.py XS $cfile.${slot}S.json
	plainframe=

## Producing the burst bit strings

	echo $cfile $arfcn $slot
	bitstringsXS $cfile $arfcn $slot

## Generating the XORs

	echo $cfile $slot $plainframe
	#./getemptyframeplain $cfile.${slot}S $plainframe
	#./getemptyframecipher $cfile.${slot}S $plainframe
	./feedemptyframe $cfile.${slot}S $plainframe
