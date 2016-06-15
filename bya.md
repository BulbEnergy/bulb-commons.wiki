# Before You Ask

Rule is simple -  if doesn't work -> first check this page, If there is no similar question ask technical team and if it's not a bug but expected system behaviour please add a Question/Answer here.

### JoinSite

<dl>
  <dt>Q: Tariffs list for selected supplier</dt>
  <dd>  A: For your current selection (Eco7/Dual and your region) EHL doesn't provide valid PaymentMethods for any tariff for given supplier. Because there none of Tariffs have selectable PaymentMethods we show no tariffs..</dd>
</dl>
 
### Portal

<dl>
  <dt>Q: On Personal page "Tariff Type" is empty</dt>
  <dd>A: We load "Tariff Type" from `Product lookup` Junifer API. There are situations where Meterpoint lookup will return us a `Product reference` that is not available yet in Product lookup. Because we cannot fetch product details we return nothing.</dd>
  <dt>Q: on UAT statement download downloads incorrect file/download doesn't work at all</dt>
  <dd>A: Junifer on UAT restore doesn't copy the PDF files - it restores production database snapshot only. Ask Junifer to update also files (communication/statements are regular files and they have to be copied. They don't do that every time</dd>
</dl>
   
   