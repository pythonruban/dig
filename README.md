# dig

for i in $(seq 1 30); do
    domain="zoho${i}.com"
    txt=$(dig +short TXT $domain)
    if [ -n "$txt" ]; then
        echo "$domain : $txt"
    else
        echo "$domain : No TXT record found"
    fi
done
