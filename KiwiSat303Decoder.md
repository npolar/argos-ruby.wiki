```json
➜  argos-ruby git:(master) ✗ rspec spec/argos/kiwisat303_decoder_spec.rb      

Argos::KiwiSat303Decoder
  sensor data = (integer/string array) ["27", 150, 201]
    #binary
      00011011 is binary for 27
    #binary_sensor_data
      should eq "000110111001011011001001"
    #day_type
      should eq 1
    #temperature
      should eq 13.0187
    #message_type
      should eq 0
    #transmissions
      should eq 3200
    #voltage
      should eq 3.536
  sensor data = (hex string) "464F96[..]"
    invalid hex should raise ArgumentError
    #data
      should eq {:message_type=>2, :voltage=>2.896, :transmissions=>512, :temperature=>44.1858}
    #sensor_data
      should eq [70, 79, 150, 194, 15, 152, 205, 139, 226, 192, 47, 229, 213, 107, 201, 223, 230, 160, 216, 54, 135, 111, 39, 150, 68, 63, 248]
  sensor data = (hex array) ["19","04", "A1"]
    Hex arrays when sensor_data_format != "hex" raises ArgumentError
    #data
      should eq {:message_type=>0, :voltage=>3.472, :transmissions=>2048, :temperature=>6.1535}
    #sensor_data = [25, 4, 161]
      should eq [25, 4, 161]

Finished in 0.00445 seconds (files took 0.08856 seconds to load)
13 examples, 0 failures
Coverage report generated for RSpec to /home/ch/github.com/argos-ruby/coverage. 152 / 524 LOC (29.01%) covered.
```