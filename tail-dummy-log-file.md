
Bash one liner to log whilst you execute a command to tail -f /tmp/test.log

```bash
for i in {0..1000000}; do 
 sleep 3s; echo "$(date +%d-%M-%y-%H:%m:%S) $i" >> /tmp/test.log; 
done

```
