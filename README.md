# Bash Day1 Assignment

## Commands Used

# Part 1: sed Operations
grep "bash" /etc/passwd >> results.txt
sed '5d' /etc/passwd >> results.txt
sed 's/bash/bourne-again/g' /etc/passwd >> results.txt

# Part 2: awk Operations
awk -F: '{print $5}' /etc/passwd >> results.txt
awk -F: '$4>100 {print $1, $3, $5}' /etc/passwd >> results.txt
awk 'NR>=10 && NR<=20 {print NR, $0}' /etc/passwd >> results.txt
awk -F: '{sum+=$4} END {print sum}' /etc/passwd >> results.txt
