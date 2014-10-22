```sh
$ argos-ascii --help
        --action={parse|source}      Action
    -a, --dest=destination           Destination directory
    -f, --format=FORMAT              Format
        --filter=FILTER              Filter lambda
    -l, --level=LEVEL                Log level: debug|info|warn|error|fatal
    -v, --version                    Library version
```

### Advanced usage
```sh
argos-ascii --level=debug --filter="lambda {|argos| [74772, 74773, 74774].include? argos[:platform].to_i }" /mnt/datasets/Tracking/ARGOS/external/Denmark/ --dest=/mnt/datasets/api.npolar.no/tracking/argos/external/Denmark 2> /mnt/datasets/Tracking/ARGOS/log/external/argos-ascii-external-Denmark-create-json.log 
```

```sh
argos-ascii --level=debug /mnt/datasets/Tracking/ARGOS/external/Øystein_Wiig_CD/1999/ --dest=/mnt/datasets/api.npolar.no/tracking/argos/external/Øystein_Wiig_CD/1999
```