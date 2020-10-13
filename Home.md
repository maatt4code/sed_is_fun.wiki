# HOWTO
## Insert Line to File
`sed -i 'ni whatever,you,want,to,insert' filename_pattern`

where:
* `-i`: in-place
* `n`: line number, so prepending header has n = 1
* `i`: insert

## Delete Line from File
`sed -i 'nd' filename_pattern`

where:
* `-i`: in-place
* `n`: line number, so deleting header has n = 1
* `d`: delete

## Replace Content from File
`sed -i 's/Pattern to look for/Pattern to replace with/g' filename_pattern`

## Manipulate line from command line
`echo 'line to manipulate' | sed -r 's/Pattern to look for/Pattern to replace with/g'`

## Escaped Characters:
* `\`
* `.`